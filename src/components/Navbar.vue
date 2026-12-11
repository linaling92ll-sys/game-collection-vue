<template>
    <header class="navbar">
        <div class="nav-container">
            <RouterLink to="/" class="logo">
                Min Spel Samling
            </RouterLink>

            <nav>
                <RouterLink to="/">Startsida</RouterLink>
                <RouterLink to="/games">Spelsamling</RouterLink>
                <RouterLink to="/about">Om webbplatsen</RouterLink>
            </nav>
        </div>
    </header>
</template>

<style scoped>
.navbar {
    background-color: #321E48;
    padding: 20px 40px;
    color: white;
}

.nav-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: white;
    font-size: 22px;
    font-weight: bold;
    text-decoration: none;
    transition: transform 0.5s ease, color 0.5s ease;
}

.logo:hover {
    color: #a78bfa;
    transform: scale(1.1); 
    transition: transform 0.5s ease;
}
nav {
    display: flex;
    gap: 30px;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 20px;
    font-weight: bold;
    transition: transform 0.5s ease, color 0.5s ease;
}

nav a:hover {
    color: #a78bfa;
    transform: scale(1.1); 
    transition: transform 0.5s ease;
}


nav a.router-link-active {
    color: #a78bfa;
}

@media (max-width: 600px) {
    .nav-container {
    flex-direction: column;
    gap: 20px;
  }

  nav {
    flex-wrap: wrap;
    justify-content: center;
    gap: 15px;
  }
}
</style>