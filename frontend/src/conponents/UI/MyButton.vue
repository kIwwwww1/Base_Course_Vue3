<template>
    <button>
        <slot></slot>
    </button>

</template>

<script>

export default {}

</script>

<style scoped>

.btn {
    padding: 10px 15px;
    margin-top: 15px;
    background-color: rgb(176, 156, 129);
    color: white;
    border-style: none;
    border-radius: 10px;
}

.btn:hover {
    background-color: rgb(111, 98, 82);
    cursor: pointer;
}

</style>