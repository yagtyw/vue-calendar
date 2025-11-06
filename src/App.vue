<template>
  <div id="app" style="padding: 20px; font-family: Arial, sans-serif;">
    <label for="locale-select">{{ translations[currentLocale].selectLanguage }}</label>
    <select id="locale-select" v-model="currentLocale">
      <option value="ru">Русский</option>
      <option value="en">English</option>
      <option value="fr">Français</option>
    </select>

    <AppCalendar
      ref="calendar"
      :initial-date="'2025-11-06'"
      :locale="currentLocale"
      @date-selected="onDateSelected"
    />

    <!-- показываем выбранную дату только если есть -->
    <div v-if="selectedDate" style="margin-top: 15px; font-weight: bold;">
      {{ translations[currentLocale].selected }}: {{ formattedDate }}
      <button 
        @click="goToSelectedDate" 
        style="margin-left: 10px; padding: 4px 8px;"
      >
        {{ translations[currentLocale].return }}
      </button>
    </div>
  </div>
</template>

<script>
// компонент календаря
import AppCalendar from './components/Calendar.vue';

export default {
  name: 'App',
  components: {
    AppCalendar // подключаем календарь
  },
  data() {
    return {
      // текущий язык интерфейса
      currentLocale: 'ru',
      // сюда попадает дата после клика
      selectedDate: null,
      // переводы для фраз
      translations: {
        ru: { 
          selectLanguage: 'Выберите язык', 
          selected: 'Вы выбрали', 
          return: 'Вернуться к дате' 
        },
        en: { 
          selectLanguage: 'Select language', 
          selected: 'You selected', 
          return: 'Return to date' 
        },
        fr: { 
          selectLanguage: 'Choisissez la langue', 
          selected: 'Vous avez choisi', 
          return: 'Retour à la date' 
        }
      }
    };
  },
  computed: {
    // форматируем дату в зависимости от языка
    formattedDate() {
      if (!this.selectedDate) {
        return '';
      }
      // toLocaleDateString сам подставит правильный формат
      return this.selectedDate.toLocaleDateString(this.currentLocale);
    }
  },
  methods: {
    // срабатывает при клике на день в календаре
    onDateSelected(date) {
      // просто сохраняем выбранную дату
      this.selectedDate = date;
    },

    // кнопка "Вернуться к дате" — переключает календарь на месяц выбранной даты
    goToSelectedDate() {
      // проверяем, что всё существует
      if (this.selectedDate && this.$refs.calendar) {
        // устанавливаем 1-е число нужного месяца
        this.$refs.calendar.currentDate = new Date(
          this.selectedDate.getFullYear(),
          this.selectedDate.getMonth(),
          1
        );
        // можно было бы сделать через пропс, но так проще для демо
      }
    }
  }
};
</script>