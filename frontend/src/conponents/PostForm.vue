<template>
    <div>
        <form @submit.prevent>
            <h4>Создание поста</h4>
            <input 
                v-model="post.title"
                class="input" type="text" 
                placeholder="Название">
            <input 
                v-model="post.body"
                class="input" 
                type="text" 
                placeholder="Описание">
            <my-button 
            class="btn"
            style="align-self: flex-end;"
            @click="create_post
            ">Добавить</my-button>
        </form>
    </div>
</template>

<script>

import MyButton from './UI/MyButton.vue'

export default {
  components: { 
    MyButton
    },
    data() {
        return {
            post: {
                title: '',
                body: '',
            }
        }
    },
    methods: {
        create_post() {
            this.post.id = Date.now()
            this.$emit('create', this.post)
            this.post = {
                title: '',
                body: '',
            }

        }
    }
}

</script>

<style scoped>

* {
    margin: 0;
    padding: 0;
    box-sizing: boeder-box;
}

.app{
    padding: 20px;
}



form {
    display: flex;
    flex-direction: column;
}

.input {
    max-width: 100%;
    border: 2px solid #000;
    padding: 10px 15px;
    margin-top: 15px;
    border-radius: 10px;
}



</style>