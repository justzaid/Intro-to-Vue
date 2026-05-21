<script>
    export default {
        name: 'MyComponent',
        props: {
        msg: {
            type: String,
            required: true
        }
        }
    }
</script>

<template>
    <div>
        <h3>{{ msg }}</h3>
    </div>
</template>

<style>
    h3 {
        color: #30475E;
    }
</style>