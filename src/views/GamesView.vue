<script setup>
import GameCard from '../components/GameCard.vue'
import { ref, onMounted} from 'vue'

const games = ref([])

// Hämtar spel
const fetchGames = async () => {
    try {
        const response = await fetch('http://localhost:3000/games')
        // Om anropet inte lyckas
        if (!response.ok) {
            throw new Error('Kunde inte hämta spelen')
        }
        // Omvandlar svaret till JavaScript och fyller vår lista
        games.value = await response.json()

    } catch (error) {
        console.error('Fel vid hämtning av spel:', error)
    }
}
// Hämtar spelen när sidan laddas
onMounted(() => {
    fetchGames()
})

</script>

<template>
    <section class="games-page">
        <h1>Min spelsamling</h1>

        <div class="games-grid">
           <GameCard
           v-for="game in games"
           :key="game._id"
           :game="game"
           />
        </div>
    </section>
</template>