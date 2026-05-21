<script>
    export default {
        name: 'MySecondComponent',
        props: {
            value: {
                type: Number,
                required: true
            }
        }
    }
</script>

<template>
    <h3>You scored <span>{{ value }}</span>%.</h3>
</template>

<style>
    span {
        color: chocolate;
    }
</style>