<template>
  <div class="calendar">
    <div class="header">
      <button @click="prevMonth">-</button>
      <span>{{ getMonthName() }} {{ currentDate.getFullYear() }}</span>
      <button @click="nextMonth">+</button>
    </div>

    <div class="weekdays">
      <span v-for="d in getWeekdays()" :key="d">{{ d }}</span>
    </div>

    <div class="days">
      <span v-for="n in getEmptyDays()" :key="'e-' + n" class="empty"></span>
      <span
        v-for="day in daysInMonth"
        :key="day"
        :class="{ selected: isSelected(day) }"
        @click="pickDay(day)"
      >
        {{ day }}
      </span>
    </div>
  </div>
</template>

<script>

import './Calendar.css'

export default {
  name: 'AppCalendar',
  props: {
    initialDate: {
      type: String,
      default: null
    },
    locale: {
      type: String,
      default: 'en'
    }
  },
  data() {
    // Определяем стартовую дату: либо из props, либо сегодня
    let startDate = new Date();
    if (this.initialDate) {
      // Парсим строку вида "2025-11-06"
      const [y, m, d] = this.initialDate.split('-').map(Number);
      // Месяц на JS — от 0, поэтому m - 1
      startDate = new Date(y, m - 1, d);
    }

    return {
      currentDate: new Date(startDate.getFullYear(), startDate.getMonth(), 1),
      selectedDate: new Date(startDate),
      months: [],
      daysShort: []
    };
  },
  computed: {
    daysInMonth() {
      return new Date(
        this.currentDate.getFullYear(),
        this.currentDate.getMonth() + 1,
        0
      ).getDate();
    }
  },
  created() {
    this.setLang(this.locale);
  },
  watch: {
    locale(newVal) {
      this.setLang(newVal);
    }
  },
  methods: {
    setLang(lang) {
      if (lang === 'ru') {
        this.months = ['Январь','Февраль','Март','Апрель','Май','Июнь','Июль','Август','Сентябрь','Октябрь','Ноябрь','Декабрь'];
        this.daysShort = ['Пн','Вт','Ср','Чт','Пт','Сб','Вс'];
      } else if (lang === 'fr') {
        this.months = ['Janvier','Février','Mars','Avril','Mai','Juin','Juillet','Août','Septembre','Octobre','Novembre','Décembre'];
        this.daysShort = ['Lun','Mar','Mer','Jeu','Ven','Sam','Dim'];
      } else {
        this.months = ['January','February','March','April','May','June','July','August','September','October','November','December'];
        this.daysShort = ['Mon','Tue','Wed','Thu','Fri','Sat','Sun'];
      }
    },

    getMonthName() {
      return this.months[this.currentDate.getMonth()] || '';
    },

    getWeekdays() {
      return this.daysShort;
    },

    getEmptyDays() {
      // getDay(): 0 = Вс, 1 = Пн, ..., 6 = Сб
      let firstDay = new Date(
        this.currentDate.getFullYear(),
        this.currentDate.getMonth(),
        1
      ).getDay();

      // Приводим к Пн=0, Вт=1, ..., Вс=6
      // Если воскресенье (0) → делаем 6
      return firstDay === 0 ? 6 : firstDay - 1;
    },

    prevMonth() {
      const y = this.currentDate.getFullYear();
      const m = this.currentDate.getMonth();
      this.currentDate = m === 0 ? new Date(y - 1, 11, 1) : new Date(y, m - 1, 1);
    },

    nextMonth() {
      const y = this.currentDate.getFullYear();
      const m = this.currentDate.getMonth();
      this.currentDate = m === 11 ? new Date(y + 1, 0, 1) : new Date(y, m + 1, 1);
    },

    pickDay(day) {
      this.selectedDate = new Date(
        this.currentDate.getFullYear(),
        this.currentDate.getMonth(),
        day
      );
      this.$emit('date-selected', new Date(this.selectedDate));
    },

    isSelected(day) {
      return (
        this.selectedDate.getDate() === day &&
        this.selectedDate.getMonth() === this.currentDate.getMonth() &&
        this.selectedDate.getFullYear() === this.currentDate.getFullYear()
      );
    }
  }
};
</script>

