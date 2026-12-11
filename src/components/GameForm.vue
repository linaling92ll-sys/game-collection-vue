<script setup>
import { ref } from 'vue'

// Sparar informationen om det nya spelet
const title = ref('')
const genre = ref('')
const rating = ref(1)
const completed = ref(false)

// Skapar en händelse som skickar det nya spelet till GamesView
const emit = defineEmits(['add-game'])

// Skickar informationen om det nya spelet
const submitForm = () => {
    emit('add-game', {
        title: title.value,
        genre: genre.value,
        rating: rating.value,
        completed: completed.value
    })
    resetForm()
}

// Tömmer formuläret efter att ett spel har lagts till
const resetForm = () => {
    title.value = ''
    genre.value = ''
    rating.value = 1
    completed.value = false
}
</script>

<template>
    <section class="game-form">
        <h1>Lägg till ett nytt spel</h1>

        <form @submit.prevent="submitForm">
            <div class="form-group">
                <label for="title">Speltitel</label>
                <input type="text" id="title" v-model="title" placeholder="Ange spelets titel" required>
            </div>
            <div class="form-group">
                <label for="genre">Genre</label>
                <select id="genre" v-model="genre" required>
                    <option value="" disabled>Välj genre</option>
                    <option value="Action">Action</option>
                    <option value="Äventyr">Äventyr</option>
                    <option value="Fantasy">Fantasy</option>
                    <option value="RPG">RPG</option>
                    <option value="Strategi">Strategi</option>
                    <option value="Sport">Sport</option>
                    <option value="Skräck">Skräck</option>
                    <option value="Simulator">Simulator</option>
                    <option value="Övrigt">Övrigt</option>
                </select>
            </div>
            <div class="form-group">
                <label for="rating">Betyg (1–10)</label>
                <input type="number" id="rating" v-model.number="rating" min="1" max="10" required>
            </div>
            <div class="form-group checkbox-group">
                <input type="checkbox" id="completed" v-model="completed">
                <label for="completed">Jag har klarat spelet</label>
            </div>
            <button type="submit" class="submit-button">
                Lägg till spel
            </button>

        </form>
    </section>
</template>

<style scoped>
.game-form {
    background-color: white;
    max-width: 550px;
    margin: 0 auto 40px;
    padding: 35px 45px;
    border-radius: 12px;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.1);
}

.game-form h1 {
    color: #321E48;
    text-align: center;
    font-size: 25px;
    margin-bottom: 30px;
}

.form-group {
    display: flex;
    flex-direction: column;
    margin-bottom: 20px;
}

.form-group label {
    display: block;
    color: #321E48;
    font-weight: bold;
    margin-bottom: 12px;
    font-size: 15px;
}

.form-group input[type="text"],
.form-group input[type="number"],
.form-group select {
    padding: 12px;
    border: 1px solid #D6C9E2;
    border-radius: 6px;
    font-size: 15px;
    outline: none;
    transition: border-color 0.2s ease;
    background-color: white;
    color: #292333;
}

.form-group input:focus,
.form-group select:focus {
    border-color: #A78BFA;
    box-shadow: 0 0 0 2px rgba(167, 139, 250, 0.15);
}

.checkbox-group {
    display: flex;
    flex-direction: row;
    align-items: center;
    gap: 10px;
}

.checkbox-group input {
    width: 18px;
    height: 18px;
    accent-color: #321E48;
    cursor: pointer;
}

.checkbox-group label {
    margin-bottom: 0;
    cursor: pointer;
}

.submit-button {
    width: 100%;
    background-color: #321E48;
    color: white;
    border: none;
    padding: 14px;
    border-radius: 6px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 10px;
    transition: background-color 0.2s ease;
}

.submit-button:hover {
    background-color: #A78BFA;
}
</style>