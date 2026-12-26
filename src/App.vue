<script setup>
import { computed, onMounted, ref, watch } from "vue";

const KEY = "den-za-dny-v1";
const today = new Date();
const iso = (d) =>
  `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
const dateFrom = (s) => {
  const [y, m, d] = s.split("-").map(Number);
  return new Date(y, m - 1, d);
};
const defaults = {
  name: "",
  birthday: "",
  interests: ["Культура", "Наука"],
  habits: [
    { id: 1, title: "Выпить стакан воды", icon: "💧" },
    { id: 2, title: "Немного подвигаться", icon: "🌿" },
    { id: 3, title: "Прочитать пару страниц", icon: "📖" },
  ],
  checks: {},
  feedback: {},
  selectedDay: iso(today),
  tarot: null,
  die: null,
  tarotDay: "",
  dieDay: "",
};
const saved = (() => {
  try {
    return { ...defaults, ...JSON.parse(localStorage.getItem(KEY) || "{}") };
  } catch {
    return defaults;
  }
})();
const state = ref(saved);
const tab = ref("Сегодня");
const showProfile = ref(!state.value.name);
const draft = ref({
  name: state.value.name,
  birthday: state.value.birthday,
  interests: [...state.value.interests],
});
const newHabit = ref("");
const addingHabit = ref(false);
const news = ref([]);
const newsStatus = ref("loading");
const newsMessage = ref("Загружаем свежие публикации…");
const monthCursor = ref(new Date(today.getFullYear(), today.getMonth(), 1));
const busy = ref(false);
const interestOptions = [
  "Культура",
  "Наука",
  "Технологии",
  "Природа",
  "Здоровье",
  "Бизнес",
  "Спорт",
  "Искусство",
];
const months = [
  "января",
  "февраля",
  "марта",
  "апреля",
  "мая",
  "июня",
  "июля",
  "августа",
  "сентября",
  "октября",
  "ноября",
  "декабря",
];
const monthNames = [
  "Январь",
  "Февраль",
  "Март",
  "Апрель",
  "Май",
  "Июнь",
  "Июль",
  "Август",
  "Сентябрь",
  "Октябрь",
  "Ноябрь",
  "Декабрь",
];
const weekday = [
  "Понедельник",
  "Вторник",
  "Среда",
  "Четверг",
  "Пятница",
  "Суббота",
  "Воскресенье",
];
const longDate = computed(() => {
  const d = dateFrom(state.value.selectedDay);
  return `${weekday[(d.getDay() + 6) % 7]}, ${d.getDate()} ${months[d.getMonth()]}`;
});
const age = computed(() => {
  if (!validBirthday(draft.value.birthday)) return null;
  const b = dateFrom(draft.value.birthday);
  let a = today.getFullYear() - b.getFullYear();
  if (today < new Date(today.getFullYear(), b.getMonth(), b.getDate())) a--;
  return a;
});
const zodiac = computed(() => sign(draft.value.birthday));
const dailyChecks = computed(
  () => state.value.checks[state.value.selectedDay] || {},
);
const completeCount = computed(
  () => state.value.habits.filter((h) => dailyChecks.value[h.id]).length,
);
const progress = computed(() =>
  state.value.habits.length
    ? Math.round((completeCount.value / state.value.habits.length) * 100)
    : 0,
);
const monthLabel = computed(
  () =>
    `${monthNames[monthCursor.value.getMonth()]} ${monthCursor.value.getFullYear()}`,
);
const calendarDays = computed(() => {
  const y = monthCursor.value.getFullYear(),
    m = monthCursor.value.getMonth(),
    start = new Date(y, m, 1),
    offset = (start.getDay() + 6) % 7,
    count = new Date(y, m + 1, 0).getDate();
  return [
    ...Array(offset).fill(null),
    ...Array.from({ length: count }, (_, i) => iso(new Date(y, m, i + 1))),
  ];
});
const selectedFortune = computed(() => {
  const d = dateFrom(state.value.selectedDay);
  const signs = [
    "Козерог",
    "Водолей",
    "Рыбы",
    "Овен",
    "Телец",
    "Близнецы",
    "Рак",
    "Лев",
    "Дева",
    "Весы",
    "Скорпион",
    "Стрелец",
  ];
  const n = (d.getDate() * 7 + d.getMonth() * 11) % 12;
  return {
    sign: signs[n],
    text: [
      "День для небольших решений. Доверьтесь спокойному темпу и оставьте место неожиданно хорошей идее.",
      "Любопытство сегодня — ваш лучший компас. Один разговор может подсказать свежий взгляд на привычное.",
      "Выберите одно важное дело и уделите ему немного внимания. Остальное подождёт своего часа.",
      "Хороший момент, чтобы заметить, как много уже получилось. Бережный ритм принесёт больше ясности.",
    ][d.getDate() % 4],
  };
});
const reasons = computed(() => {
  const active = state.value.interests;
  const liked = Object.entries(state.value.feedback).filter(
    ([, v]) => v === "like",
  ).length;
  const hidden = Object.values(state.value.feedback).filter(
    (v) => v === "hide",
  ).length;
  return `${active.length} интереса · ${liked} понравилось · ${hidden} скрыто`;
});
const sortedNews = computed(() =>
  [...news.value]
    .map((item) => ({ ...item, score: relevance(item) }))
    .sort((a, b) => b.score - a.score),
);
watch(state, (v) => localStorage.setItem(KEY, JSON.stringify(v)), {
  deep: true,
});
watch(
  () => [...state.value.interests],
  () => loadNews(),
  { deep: true },
);
onMounted(() => loadNews());

function validBirthday(s) {
  if (!s) return false;
  const d = dateFrom(s);
  return !Number.isNaN(+d) && d <= today && d >= new Date(1900, 0, 1);
}
function sign(s) {
  if (!validBirthday(s)) return "";
  const d = dateFrom(s),
    m = d.getMonth() + 1,
    day = d.getDate();
  const ranges = [
    [1, 20, "Козерог"],
    [2, 19, "Водолей"],
    [3, 20, "Рыбы"],
    [4, 20, "Овен"],
    [5, 21, "Телец"],
    [6, 21, "Близнецы"],
    [7, 22, "Рак"],
    [8, 23, "Лев"],
    [9, 23, "Дева"],
    [10, 23, "Весы"],
    [11, 22, "Скорпион"],
    [12, 22, "Стрелец"],
    [12, 31, "Козерог"],
  ];
  return (
    ranges.find(([rm, rd]) => m < rm || (m === rm && day <= rd))?.[2] ||
    "Козерог"
  );
}
function saveProfile() {
  if (draft.value.birthday && !validBirthday(draft.value.birthday)) return;
  state.value.name = draft.value.name.trim();
  state.value.birthday = draft.value.birthday;
  state.value.interests = [...draft.value.interests];
  showProfile.value = false;
}
function toggleInterest(i) {
  draft.value.interests = draft.value.interests.includes(i)
    ? draft.value.interests.filter((x) => x !== i)
    : [...draft.value.interests, i];
}
function editProfile() {
  draft.value = {
    name: state.value.name,
    birthday: state.value.birthday,
    interests: [...state.value.interests],
  };
  showProfile.value = true;
}
function toggleHabit(id) {
  const day = state.value.selectedDay;
  state.value.checks[day] ||= {};
  state.value.checks[day][id] = !state.value.checks[day][id];
}
function addHabit() {
  const title = newHabit.value.trim();
  if (!title) return;
  state.value.habits.push({
    id: Date.now(),
    title,
    icon: ["✨", "🌱", "☀️", "🧘"][state.value.habits.length % 4],
  });
  newHabit.value = "";
  addingHabit.value = false;
}
function removeHabit(id) {
  state.value.habits = state.value.habits.filter((h) => h.id !== id);
  for (const day of Object.values(state.value.checks)) delete day[id];
}
function shiftMonth(n) {
  monthCursor.value = new Date(
    monthCursor.value.getFullYear(),
    monthCursor.value.getMonth() + n,
    1,
  );
}
function chooseDay(day) {
  if (day) {
    state.value.selectedDay = day;
    tab.value = "Сегодня";
  }
}
function isToday(day) {
  return day === iso(today);
}
function hasDone(day) {
  return Object.values(state.value.checks[day] || {}).some(Boolean);
}
function queryForInterest(i) {
  return (
    {
      Культура: "искусство OR культура",
      Наука: "наука OR исследования",
      Технологии: "технологии OR IT",
      Природа: "природа OR экология",
      Здоровье: "здоровье OR медицина",
      Бизнес: "бизнес OR экономика",
      Спорт: "спорт",
      Искусство: "искусство OR дизайн",
    }[i] || i
  );
}
async function loadNews() {
  busy.value = true;
  newsStatus.value = "loading";
  newsMessage.value = "Ищем свежие публикации по вашим интересам…";
  const interests = state.value.interests.length
    ? state.value.interests
    : ["мир"];
  const query = interests.slice(0, 3).map(queryForInterest).join(" OR ");
  const rss = `https://news.google.com/rss/search?q=${encodeURIComponent(query)}&hl=ru&gl=RU&ceid=RU:ru`;
  try {
    const url = `https://api.rss2json.com/v1/api.json?rss_url=${encodeURIComponent(rss)}`;
    const res = await fetch(url);
    if (!res.ok) throw new Error("Сервис новостей ответил ошибкой.");
    const data = await res.json();
    if (data.status !== "ok" || !data.items?.length)
      throw new Error(
        "Пока нет публикаций по выбранным интересам. Попробуйте обновить подборку позже.",
      );
    news.value = data.items.slice(0, 18).map((x) => ({
      title: x.title,
      link: x.link,
      source: x.author || new URL(x.link).hostname.replace(/^www\./, ""),
      date: x.pubDate,
      description: x.description
        ?.replace(/<[^>]*>/g, " ")
        .replace(/\s+/g, " ")
        .trim()
        .slice(0, 180),
    }));
    newsStatus.value = "ready";
  } catch (e) {
    news.value = [];
    newsStatus.value = "error";
    newsMessage.value = `Не удалось получить реальные новости: ${e.message} Проверьте подключение и попробуйте ещё раз.`;
  } finally {
    busy.value = false;
  }
}
function relevance(item) {
  const text = `${item.title} ${item.description}`.toLowerCase();
  let score = 0;
  for (const i of state.value.interests)
    if (
      text.includes(i.toLowerCase()) ||
      text.includes(queryForInterest(i).split(" OR ")[0].toLowerCase())
    )
      score += 3;
  const f = state.value.feedback[item.link];
  if (f === "like") score += 8;
  if (f === "hide") score -= 100;
  return score;
}
function react(item, value) {
  state.value.feedback[item.link] =
    state.value.feedback[item.link] === value ? "" : value;
}
function resetAdaptation() {
  state.value.feedback = {};
}
function drawTarot() {
  const cards = [
    ["Звезда", "Надежда и вдохновение"],
    ["Сила", "Мягкая настойчивость"],
    ["Солнце", "Ясность и радость"],
    ["Отшельник", "Время услышать себя"],
    ["Колесо Фортуны", "Будьте открыты переменам"],
    ["Умеренность", "Найдите свой баланс"],
    ["Маг", "Используйте то, что уже есть"],
    ["Мир", "Заметьте завершённый путь"],
  ];
  const idx = Math.floor(Math.random() * cards.length);
  state.value.tarot = {
    ...{ name: cards[idx][0], meaning: cards[idx][1] },
    id: Date.now(),
  };
  state.value.tarotDay = state.value.selectedDay;
}
function rollDie() {
  const val = Math.floor(Math.random() * 6) + 1;
  state.value.die = val;
  state.value.dieDay = state.value.selectedDay;
}
function formatTime(s) {
  if (!s) return "";
  const d = new Date(s);
  return Number.isNaN(+d)
    ? ""
    : new Intl.DateTimeFormat("ru-RU", {
        day: "numeric",
        month: "short",
      }).format(d);
}
</script>

<template>
  <div class="app-shell">
    <header class="topbar">
      <a class="brand" href="#" @click.prevent="tab = 'Сегодня'"
        ><span class="brand-mark">д.</span
        ><span>день<span class="brand-light">заднём</span></span></a
      >
      <nav class="main-nav">
        <button
          v-for="item in ['Сегодня', 'Календарь', 'Настроение']"
          :key="item"
          :class="{ active: tab === item }"
          @click="tab = item"
        >
          {{ item }}
        </button>
      </nav>
      <button class="profile-button" @click="editProfile">
        <span class="avatar">{{
          state.name ? state.name.slice(0, 1).toUpperCase() : "✳"
        }}</span
        ><span>{{ state.name || "Мой профиль" }}</span
        ><span class="chevron">⌄</span>
      </button>
    </header>
    <main class="page-wrap">
      <section class="welcome-row">
        <div>
          <div class="eyebrow">
            <span class="live-dot"></span> {{ longDate }}
            <span class="eyebrow-sep">·</span> Твой личный день
          </div>
          <h1>
            {{ state.name ? `Привет, ${state.name}` : "День начинается здесь"
            }}<span class="wave">✳</span>
          </h1>
          <p class="welcome-sub">
            Немного заботы о себе, ясности и хороших историй.
          </p>
        </div>
        <button class="date-picker" @click="tab = 'Календарь'">
          <span class="date-icon">▦</span
          ><span
            ><b
              >{{ dateFrom(state.selectedDay).getDate() }}
              {{ months[dateFrom(state.selectedDay).getMonth()] }}</b
            ><small>выбранный день</small></span
          ><span>↗</span>
        </button>
      </section>
      <div v-if="tab === 'Календарь'" class="calendar-view panel">
        <div class="section-heading">
          <div>
            <span class="section-kicker">ТВОЙ РИТМ</span>
            <h2>Календарь</h2>
          </div>
          <div class="month-nav">
            <button @click="shiftMonth(-1)">←</button><b>{{ monthLabel }}</b
            ><button @click="shiftMonth(1)">→</button>
          </div>
        </div>
        <div class="calendar-grid full">
          <span
            v-for="d in ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']"
            :key="d"
            class="weekday"
            >{{ d }}</span
          ><button
            v-for="(day, i) in calendarDays"
            :key="i"
            class="calendar-day"
            :class="{
              empty: !day,
              chosen: day === state.selectedDay,
              today: isToday(day),
            }"
            :disabled="!day"
            @click="chooseDay(day)"
          >
            {{ day ? dateFrom(day).getDate() : ""
            }}<i v-if="day && hasDone(day)"></i>
          </button>
        </div>
        <div class="calendar-foot">
          <span class="legend-dot"></span> Есть выполненные привычки
          <span class="legend-current"></span> Выбранный день
        </div>
      </div>
      <div v-else-if="tab === 'Настроение'" class="panel mood-panel">
        <span class="section-kicker">НЕБОЛЬШАЯ ПАУЗА</span>
        <h2>Как ты сегодня?</h2>
        <p>Выбери то, что ближе сейчас. Ответ останется только у тебя.</p>
        <div class="mood-options">
          <button
            v-for="m in [
              ['☀️', 'Воодушевлённо'],
              ['🌤️', 'Спокойно'],
              ['☁️', 'Немного устал'],
              ['🌧️', 'Непросто'],
            ]"
            :key="m[1]"
            :class="{
              chosen: state.checks[`mood-${state.selectedDay}`] === m[1],
            }"
            @click="state.checks[`mood-${state.selectedDay}`] = m[1]"
          >
            <span>{{ m[0] }}</span
            >{{ m[1] }}
          </button>
        </div>
        <div class="mood-note">
          Твоё настроение:
          <b>{{
            state.checks[`mood-${state.selectedDay}`] || "ещё не отмечено"
          }}</b>
        </div>
      </div>
      <template v-else>
        <section class="dashboard-grid">
          <article class="panel habit-panel">
            <div class="section-heading">
              <div>
                <span class="section-kicker">МАЛЕНЬКИЕ ШАГИ</span>
                <h2>Мои привычки</h2>
              </div>
              <button
                class="round-add"
                title="Добавить привычку"
                @click="addingHabit = !addingHabit"
              >
                ＋
              </button>
            </div>
            <div class="habit-progress">
              <div class="progress-copy">
                <span
                  >{{ completeCount }} из {{ state.habits.length }} на
                  сегодня</span
                ><b>{{ progress }}%</b>
              </div>
              <div class="progress-track">
                <i :style="{ width: progress + '%' }"></i>
              </div>
            </div>
            <form
              v-if="addingHabit"
              class="add-habit"
              @submit.prevent="addHabit"
            >
              <input
                v-model="newHabit"
                autofocus
                placeholder="Например, сделать паузу"
                maxlength="42"
              /><button>Добавить</button>
            </form>
            <div class="habit-list">
              <div
                v-for="habit in state.habits"
                :key="habit.id"
                class="habit-row"
                :class="{ done: dailyChecks[habit.id] }"
              >
                <button
                  class="habit-check"
                  :aria-label="`Отметить: ${habit.title}`"
                  @click="toggleHabit(habit.id)"
                >
                  {{ dailyChecks[habit.id] ? "✓" : "" }}</button
                ><span class="habit-icon">{{ habit.icon }}</span
                ><span class="habit-title">{{ habit.title }}</span
                ><button
                  class="delete-habit"
                  title="Удалить привычку"
                  @click="removeHabit(habit.id)"
                >
                  ×
                </button>
              </div>
              <div v-if="!state.habits.length" class="empty-habits">
                Добавь первую привычку кнопкой ＋
              </div>
            </div>
            <div class="habit-foot">
              <span class="tiny-spark">✦</span> Отметки сохраняются отдельно для
              каждого дня
            </div>
          </article>
          <article class="panel mini-calendar">
            <div class="section-heading">
              <div>
                <span class="section-kicker">ПЛАНЫ И ДНИ</span>
                <h2>{{ monthLabel }}</h2>
              </div>
              <div class="month-nav">
                <button @click="shiftMonth(-1)">←</button
                ><button @click="shiftMonth(1)">→</button>
              </div>
            </div>
            <div class="calendar-grid">
              <span
                v-for="d in ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']"
                :key="d"
                class="weekday"
                >{{ d }}</span
              ><button
                v-for="(day, i) in calendarDays"
                :key="i"
                class="calendar-day"
                :class="{
                  empty: !day,
                  chosen: day === state.selectedDay,
                  today: isToday(day),
                }"
                :disabled="!day"
                @click="chooseDay(day)"
              >
                {{ day ? dateFrom(day).getDate() : ""
                }}<i v-if="day && hasDone(day)"></i>
              </button>
            </div>
            <button class="text-link" @click="tab = 'Календарь'">
              Открыть календарь <span>↗</span>
            </button>
          </article>
        </section>
        <section class="lower-grid">
          <article class="panel oracle-panel">
            <div class="section-heading">
              <div>
                <span class="section-kicker">НАСТРОЕНИЕ ДНЯ</span>
                <h2>Небесная заметка <span class="spark-small">✴</span></h2>
              </div>
              <span class="oracle-date"
                >{{ dateFrom(state.selectedDay).getDate() }}.{{
                  String(dateFrom(state.selectedDay).getMonth() + 1).padStart(
                    2,
                    "0",
                  )
                }}</span
              >
            </div>
            <div class="zodiac-line">
              <span class="zodiac-symbol">☾</span>
              <div>
                <b>{{ selectedFortune.sign }}</b
                ><span>Для выбранного дня</span>
              </div>
            </div>
            <p class="fortune-text">{{ selectedFortune.text }}</p>
            <div class="disclaimer">
              <span>✧</span> Развлечение и повод для размышления, не
              предсказание.
            </div>
          </article>
          <article class="panel play-panel">
            <div class="section-heading">
              <div>
                <span class="section-kicker">ПАРА МИНУТ ДЛЯ СЕБЯ</span>
                <h2>Случайный знак</h2>
              </div>
              <span class="play-star">✳</span>
            </div>
            <div class="play-row">
              <div
                class="card-symbol"
                :class="{
                  revealed: state.tarot && state.tarotDay === state.selectedDay,
                }"
              >
                <template
                  v-if="state.tarot && state.tarotDay === state.selectedDay"
                  ><span>✧</span><small>{{ state.tarot.name }}</small></template
                ><template v-else><span>✷</span><small>карта</small></template>
              </div>
              <div class="play-description">
                <b>Карта дня</b
                ><span
                  v-if="state.tarot && state.tarotDay === state.selectedDay"
                  >{{ state.tarot.meaning }}</span
                ><span v-else>Вытяни карту для вдохновения</span
                ><button class="small-action" @click="drawTarot">
                  {{
                    state.tarot && state.tarotDay === state.selectedDay
                      ? "Вытянуть ещё"
                      : "Вытянуть карту"
                  }}
                  <span>↗</span>
                </button>
              </div>
            </div>
            <div class="play-divider"></div>
            <div class="play-row">
              <div
                class="die-symbol"
                :class="{
                  rolled: state.die && state.dieDay === state.selectedDay,
                }"
              >
                {{
                  state.die && state.dieDay === state.selectedDay
                    ? state.die
                    : "⚄"
                }}
              </div>
              <div class="play-description">
                <b>Бросок кубика</b
                ><span>{{
                  state.die && state.dieDay === state.selectedDay
                    ? `Выпало ${state.die} · захочешь — брось снова`
                    : "Случайное число от 1 до 6"
                }}</span
                ><button class="small-action" @click="rollDie">
                  Бросить кубик <span>↗</span>
                </button>
              </div>
            </div>
            <div class="disclaimer">
              <span>✧</span> Карта и кубик появляются по нажатию. Можно
              повторять.
            </div>
          </article>
        </section>
        <section class="panel news-panel">
          <div class="section-heading news-heading">
            <div>
              <span class="section-kicker">МИР ВОКРУГ ТЕБЯ</span>
              <h2>
                Истории, которые могут понравиться
                <span class="spark-small">✺</span>
              </h2>
              <p class="news-sub">Подборка по твоим интересам и откликам.</p>
            </div>
            <button class="refresh-button" :disabled="busy" @click="loadNews">
              {{ busy ? "Обновляем…" : "↻ Обновить" }}
            </button>
          </div>
          <div class="news-context">
            <span>Настройка подборки</span><b>{{ reasons }}</b
            ><button @click="resetAdaptation">Сбросить отклики</button>
          </div>
          <div v-if="newsStatus === 'loading'" class="news-state">
            <span class="loader"></span><span>{{ newsMessage }}</span>
          </div>
          <div
            v-else-if="newsStatus === 'error'"
            class="news-state error-state"
          >
            <span class="error-icon">!</span>
            <div>
              <b>Лента временно недоступна</b>
              <p>{{ newsMessage }}</p>
              <button class="small-action" @click="loadNews">
                Попробовать ещё раз ↗
              </button>
            </div>
          </div>
          <div
            v-else-if="
              !sortedNews.filter((n) => state.feedback[n.link] !== 'hide')
                .length
            "
            class="news-state"
          >
            Для этой подборки пока нет публикаций. Измени интересы или обнови
            ленту.
          </div>
          <div v-else class="news-list">
            <article
              v-for="(item, index) in sortedNews
                .filter((n) => state.feedback[n.link] !== 'hide')
                .slice(0, 6)"
              :key="item.link"
              class="news-item"
            >
              <span class="news-index">{{
                String(index + 1).padStart(2, "0")
              }}</span>
              <div class="news-copy">
                <a :href="item.link" target="_blank" rel="noopener noreferrer"
                  >{{ item.title }} <span>↗</span></a
                >
                <p v-if="item.description">{{ item.description }}</p>
                <div class="news-meta">
                  <b>{{ item.source }}</b
                  ><span>{{ formatTime(item.date) }}</span
                  ><span v-if="item.score > 0" class="match-tag"
                    >✦ совпало с интересами</span
                  >
                </div>
              </div>
              <div class="news-actions">
                <button
                  :class="{ selected: state.feedback[item.link] === 'like' }"
                  title="Интересно"
                  @click="react(item, 'like')"
                >
                  ♡</button
                ><button
                  :class="{ selected: state.feedback[item.link] === 'hide' }"
                  title="Не интересно"
                  @click="react(item, 'hide')"
                >
                  ⌁
                </button>
              </div>
            </article>
          </div>
          <div class="news-foot">
            Новости из Google News RSS. Открой публикацию, чтобы прочитать у
            источника.
          </div>
        </section>
      </template>
      <footer class="page-footer">
        <span>день за днём <b>✳</b></span
        ><span>Твой личный ритм — по твоим правилам.</span
        ><button @click="editProfile">Настроить профиль ↗</button>
      </footer>
    </main>
    <div
      v-if="showProfile"
      class="modal-backdrop"
      @click.self="showProfile = false"
    >
      <section class="profile-modal">
        <button class="modal-close" @click="showProfile = false">×</button
        ><span class="section-kicker">ТВОЁ ПРОСТРАНСТВО</span>
        <h2>Пара слов о тебе</h2>
        <p class="modal-intro">Так мы настроим страницу под твой ритм.</p>
        <label class="field-label"
          >Как тебя зовут?<input
            v-model="draft.name"
            placeholder="Имя или nickname"
            maxlength="32" /></label
        ><label class="field-label"
          >Дата рождения <span class="optional">необязательно</span
          ><input v-model="draft.birthday" type="date" :max="iso(today)"
        /></label>
        <div
          v-if="draft.birthday && !validBirthday(draft.birthday)"
          class="field-error"
        >
          Укажи реальную дату не позднее сегодняшнего дня.
        </div>
        <div v-if="age !== null" class="birth-result">
          {{ age }} лет <span>·</span> {{ zodiac }}
          <small>Знак зодиака — развлекательная информация.</small>
        </div>
        <div class="field-label">
          Что тебе интересно?
          <div class="interest-picker">
            <button
              v-for="interest in interestOptions"
              :key="interest"
              :class="{ picked: draft.interests.includes(interest) }"
              @click="toggleInterest(interest)"
            >
              {{ interest }}
              <span>{{ draft.interests.includes(interest) ? "✓" : "＋" }}</span>
            </button>
          </div>
        </div>
        <div class="modal-actions">
          <button
            class="save-button"
            :disabled="!!draft.birthday && !validBirthday(draft.birthday)"
            @click="saveProfile"
          >
            Сохранить профиль <span>↗</span></button
          ><button class="skip-button" @click="showProfile = false">
            Позже
          </button>
        </div>
        <small class="privacy-note"
          >Профиль хранится в этом браузере и никуда не отправляется.</small
        >
      </section>
    </div>
  </div>
</template>
