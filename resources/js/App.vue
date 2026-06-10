<template>
    <div style="font-family: sans-serif; text-align: center; padding: 20px">
        <h1>Laravel + Vue 3</h1>
        <nav style="margin-bottom: 20px">
            <router-link to="/">Home</router-link> |
            <router-link to="/about">About</router-link>
        </nav>
        <hr />
        <main style="margin-top: 20px">
            <router-view />
        </main>
    </div>
</template>

<style scoped>
a {
    margin: 0 10px;
    color: #42b983;
    text-decoration: none;
}
.router-link-active {
    font-weight: bold;
    text-decoration: underline;
}
</style>
