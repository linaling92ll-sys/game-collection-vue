<script setup>
import GameCard from '../components/GameCard.vue'
import GameForm from '../components/GameForm.vue'
import { ref, onMounted} from 'vue'
const API_URL = 'https://game-collection-api-qwdp.onrender.com'

const games = ref([])

// Sparar ID på spelet som användaren vill ta bort
const gameToDelete = ref(null)

// Visar ett bekräftelsemeddelande efter borttagning
const successMessage = ref('')

// Visar ett felmeddelande om något går fel
const errorMessage = ref('')

// Hämtar spel
const fetchGames = async () => {
    try {
        const response = await fetch(`${API_URL}/games`)
        // Om anropet inte lyckas
        if (!response.ok) {
            throw new Error('Kunde inte hämta spelen')
        }
        // Omvandlar svaret till JavaScript och fyller vår lista
        games.value = await response.json()
        errorMessage.value = ''

    } catch (error) {
        console.error('Fel vid hämtning av spel:', error)
        errorMessage.value = 'Det gick inte att hämta spelen. Försök igen senare.'
    }
}

// Lägger till ett nytt spel i databasen
const addGame = async (newGame) => {
    try {
        const response = await fetch(`${API_URL}/games`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(newGame)
        })

        if (!response.ok) {
            throw new Error('Kunde inte lägga till spelet')
        }

        // Hämtar den uppdaterade spelsamlingen
        await fetchGames()
        errorMessage.value = ''

        successMessage.value = 'Spelet har lagts till!'
        setTimeout(() => {
            successMessage.value = ''
        }, 2000)

    } catch (error) {
        console.error('Fel vid tillägg av spel:', error)
        errorMessage.value = 'Det gick inte att lägga till spelet. Kontrollera uppgifterna och försök igen.'
    }
}

// Öppnar bekräftelserutan för valt spel
const confirmDelete = (id) => {
    gameToDelete.value = id
}

// Stänger bekräftelserutan utan att ta bort spelet
const cancelDelete = () => {
    gameToDelete.value = null
}

// Tar bort spelet efter att användaren bekräftat
const deleteGame = async () => {
    const id = gameToDelete.value

    try {
        const response = await fetch(`${API_URL}/games/${id}`, {
            method: 'DELETE'
        })

        if (!response.ok) {
            throw new Error('Kunde inte ta bort spelet')
        }

        // Stänger bekräftelserutan
        gameToDelete.value = null

        // Hämtar den uppdaterade spelsamlingen
        await fetchGames()
        errorMessage.value = ''
        
        // Visar ett meddelande
        successMessage.value = 'Spelet har tagits bort!'

        // Döljer meddelandet efter 3 sekunder
        setTimeout(() => {
            successMessage.value = ''
        }, 3000)

    } catch (error) {
        console.error('Fel vid borttagning av spel:', error)
        errorMessage.value = 'Det gick inte att ta bort spelet. Försök igen.'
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

        <GameForm @add-game="addGame" />

        <div class="games-grid">
           <GameCard
           v-for="game in games"
           :key="game._id"
           :game="game"
           @delete-game="confirmDelete"
           />
        </div>
        <div v-if="gameToDelete" class="confirmation-overlay">
    <div class="confirmation-box">
        <h2>Ta bort spel?</h2>
        <p>Är du säker på att du vill ta bort detta spel?</p>

        <button @click="deleteGame">Ja, ta bort</button>
        <button @click="cancelDelete">Avbryt</button>
    </div>
</div>

<p v-if="successMessage" class="success-message">
    {{ successMessage }}
</p>
<p v-if="errorMessage" class="error-message">
    {{ errorMessage }}
</p>
    </section>
</template>

<style scoped>
.games-page {
    background-color: #F5F0FA;
    min-height: 100vh;
    padding: 50px 30px;
}

.games-page h1 {
    color: #321E48;
    text-align: center;
    font-size: 36px;
    margin-bottom: 40px;
}

.games-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 25px;
    max-width: 1200px;
    margin: 0 auto;
}

.confirmation-overlay {
    position: fixed;
    inset: 0;
    background-color: rgba(0, 0, 0, 0.5);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1000;
}

.confirmation-box {
    background-color: white;
    padding: 35px;
    border-radius: 12px;
    text-align: center;
    max-width: 400px;
    width: 90%;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.confirmation-box h2 {
    color: #321E48;
    margin-bottom: 15px;
}

.confirmation-box p {
    color: #292333;
    margin-bottom: 25px;
}

.confirmation-box button {
    background-color: #321E48;
    color: white;
    border: none;
    padding: 10px 18px;
    border-radius: 6px;
    cursor: pointer;
    margin: 5px;
}

.confirmation-box button:hover {
    background-color: #A78BFA;
}

.success-message {
   position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background-color: #e2f5e9;
    color: #246b3c;
    padding: 25px 40px;
    border-radius: 12px;
    text-align: center;
    font-size: 18px;
    font-weight: bold;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
    z-index: 1001;
}

.error-message {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background-color: #fde8e8;
    color: #a12626;
    padding: 25px 40px;
    border-radius: 12px;
    text-align: center;
    font-size: 18px;
    font-weight: bold;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
    z-index: 1001;
}
</style>