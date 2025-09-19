<template>
    <SignUpForm />
</template>
<script>
import SignUpForm from "./components/SignUpForm.vue"

export default {
    name: "App",
    components: {
        SignUpForm,
    },
}
</script>
<style>
body {
    margin: 0;
    background: #eee;
    text-align: center;
    font-family: Arial, Helvetica, sans-serif;
}
</style>
