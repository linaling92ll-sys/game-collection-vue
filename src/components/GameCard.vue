<script setup>
// Tar emot information om ett spel från föräldrakomponenten.
defineProps({
    game: {
        type: Object,
        required: true
    }
})

// Skickar en händelse till föräldrakomponenten när ett spel ska tas bort.
defineEmits(['delete-game'])
</script>

<template>
    <article class="game-card">
        <h3>{{ game.title }}</h3>
        <p>Genre: {{ game.genre }}</p>
        <p>Betyg: {{ game.rating }}/10</p>
        <p>{{ game.completed ? 'Avklarat' : 'Inte avklarat' }}</p>

        <button @click="$emit('delete-game', game._id)">
            Ta bort spel
        </button>
    </article>
</template>

<style scoped>
.game-card {
    background-color: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
    color: #292333;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.game-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 6px 18px rgba(50, 30, 72, 0.18);
}

.game-card h3 {
    color: #321E48;
    font-size: 22px;
    margin-bottom: 15px;
    border-bottom: 2px solid #E5D9F2;
    padding-bottom: 12px;
}

.game-card p {
    margin-bottom: 10px;
    font-size: 16px;
    line-height: 1.5;
}

.game-card button {
    background-color: #321E48;
    color: white;
    border: none;
    padding: 10px 18px;
    border-radius: 6px;
    cursor: pointer;
    margin-top: 10px;
    font-size: 14px;
    transition: background-color 0.2s ease;
}

.game-card button:hover {
    background-color: #A78BFA;
}
</style>