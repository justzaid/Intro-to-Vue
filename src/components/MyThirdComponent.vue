<script>
    export default {
        name: 'MyThirdComponent',
        props: ['message', 'nextMessage']
    }
</script>

<template>
    <h2>{{ message }}</h2>
    <button>{{ nextMessage }}</button>
</template>