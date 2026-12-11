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
              Från magiska fantasyvärldar och spännande äventyr
              till fartfylld action – här finns det plats för alla
              typer av spel.
            </p>
            <p>
              Något som jag alltid har tyckt om sedan jag var lite är att spela tv-spel.
              Det var min ena storebror som introducerade mig till spelvärlden.
            </p>
            <p>
              Ofta när jag kom hem från skolan så satte sig jag och min strorebror och spelade tillsammans.
              Nu så spelar jag oftast på kvällarna när barnen har lagt sig och man har lite tid över till sig själv.
            </p>
            <p>
              Jag tycker bäst om att spela öppen värld spel, action rpg och fantacy. Just nu spelar jag GTA VI och det kommer ta ett tag att klara ut.
            </p>
            <p>
              Gå gärna in på sidan "Spelsamling" och titta på några av spelen som jag har spelat ut och vilka som jag inte har spelat klart än.
            </p>

            <RouterLink to="/games" class="button">
              Utforska spelsamlingen
            </RouterLink>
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
  background-color: white;
  padding: 50px 20px;
  text-align: center;
  max-width: 900px;
  margin: 20px auto 40px;
  border-radius: 12px;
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
  font-size:18px;
  transition: background-color 0.3s ease;
}

.button:hover {
  background-color: #A78BFA;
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
