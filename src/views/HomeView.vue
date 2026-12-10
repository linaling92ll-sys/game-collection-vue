<script setup>
import heroBanner from '../assets/hero-banner.jpg';
</script>

<template>
   <section class="home">
        <div class="hero">
          <img :src="heroBanner" alt="Fantasy spelvärld" class="banner">

          <div class="welcome">
            <h1>Välkommen till Min Spel Samling!</h1>
            <p>
                Upptäck, samla och håll koll på dina favoritspel.
                Här kan du skapa din egen personliga spelsamling.
            </p>

            <RouterLink to="/games" class="button">
              Utforska spelsamlingen
            </RouterLink>
          </div>
          <div class="info-section">
            <h2>För alla som älskar spel</h2>
            <p>
              Från magiska fantasyvärldar och spännande äventyr
              till fartfylld action – här finns det plats för alla
              typer av spel. Bygg upp din samling och låt ditt
              spelintresse ta plats!
            </p>
          </div>
        </div>
    </section>
</template>

<style scoped>
.home {
    background-color: #F5F0FA;
    min-height: 70vh;
    padding: 0;
}

.hero {
    max-width: 100%;
    margin: 0;
    text-align: center;
}

.banner {
  display: block;
  width: 100%;
  height: min(56.25vw, 650px);
    object-fit: cover;
    object-position: center;
}

.welcome {
  padding: 35px 20px;
}

.welcome h1 {
    color: #321E48;
    font-size: 40px;
    margin-bottom: 20px;
}

.welcome p {
    color: #292333;
    font-size: 20px;
    line-height: 1.6;
    margin-bottom: 25px;
}

.button {
  display: inline-block;
  background-color: #321E48;
  color: white;
  padding: 14px 28px;
  border-radius: 8px;
  text-decoration: none;
  font-weight: bold;
  transition: background-color 0.3s ease;
}

.button:hover {
    background-color: #A78BFA;
}

.info-section {
    background-color: white;
    padding: 50px 20px;
    text-align: center;
    max-width: 900px;
    margin: 20px auto 40px;
    border-radius: 12px;
}

.info-section h2 {
    color: #321E48;
    font-size: 30px;
    margin-bottom: 20px;
}

.info-section p {
    color: #292333;
    font-size: 18px;
    line-height: 1.7;
}

@media (max-width: 600px) {
  .banner {
    height: 220px;
  }  
  
  .welcome h1 {
        font-size: 30px;
    }

    .welcome p {
        font-size: 17px;
    }
}
</style>
