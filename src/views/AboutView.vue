<template>
  <section class="about-page">
    <h1>Om Min Spel Samling</h1>

    <div class="about-content">
      <h2>Om Webbplatsen</h2>
      <p>
        Min Spel Samling är en webbplats för dig som älskar spel och vill samla dina favorit spel på ett och samma ställe.
        Här kan du enkelt hålla koll på vilka spel du har spelat och vilka som du inte har spelat.
      </p>
      <h2>Vad kan du göra?</h2>
      <p>
        Du kan lägga till nya spel, välja genre, sätta betyg på spelet och markera om du har klarat ett spel.
        Du kan även ta bort spel som du inte längre vill ha i din samling.
      </p>
      <h2>Min reflektion om att arbeta med Vue</h2>
      <p>
        Jag tyckte det var roligt att arbeta med Vue. Eftersom jag tidigare har arbetat med Angular så kändes mycket bekant, och jag kunde
        känna igen flera av grundprinciperna och arbetssätten. Detta gjorde att jag relativt snabbt kunde komma in i Vue och förstå hur ramverket fungerar.
        Själva dokumentationen för Vue var också väldigt bra. Det var enkelt att hitta det man letade efter och den var lätt att förstå.
      </p>
      <p>
        Jag uppskattar särskilt hur man kan dela upp webbplatsen i mindre komponenter och återanvända dem på olika sidor. Jag tyckte också att det var smidigt att arbeta med reaktiv data
        och koppla samman formulär från API:et.
      </p>
      <p>
        Sammanlagt så tycker jag att Vue är ett lättförståligt och smidigt ramverk att arbeta med. Det har varit intressant att lära sig ett nytt ramverk och samtidigt
        kunna använda erfarenheter från tidigare arbete med Angular.
      </p>
    </div>
  </section>
</template>

<style scoped>
.about-page {
    background-color: #F5F0FA;
    min-height: auto;
    padding: 50px 30px 0;
}

.about-page h1 {
    color: #321E48;
    text-align: center;
    font-size: 36px;
    margin-bottom: 40px;
}

.about-content {
    background-color: white;
    max-width: 900px;
    margin: 0 auto;
    padding: 45px;
    border-radius: 12px;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.1);
}

.about-content h2 {
    color: #321E48;
    font-size: 24px;
    margin-bottom: 15px;
    margin-top: 30px;
}

.about-content h2:first-child {
    margin-top: 0;
}

.about-content p {
    color: #292333;
    font-size: 17px;
    line-height: 1.8;
    margin-bottom: 25px;
}

@media (max-width: 600px) {
    .about-page {
        padding: 35px 15px;
    }

    .about-content {
        padding: 25px;
    }

    .about-page h1 {
        font-size: 29px;
    }
}
</style>
