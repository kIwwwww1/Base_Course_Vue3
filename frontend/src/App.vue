<template>
    <div class="app">
        <form @submit.prevent>
            <h4>Создание поста</h4>
            <input 
                v-bind:value="title"
                @input="title = $event.target.value" 
                class="input" type="text" 
                placeholder="Название">
            <input 
                v-bind:value="body" 
                @input="body = $event.target.value" 
                class="input" 
                type="text" 
                placeholder="Описание">
            <button class="btn" @click="create_post">Добавить</button>
        </form>
        <div class="post" v-for="post in posts">
            <div><strong>Название:</strong> {{ post.title }}</div>
            <div><strong>Описание:</strong> {{ post.body }}</div>
        </div>
    </div>
</template>

<script>

export default {
    data() {
        return{
            posts: [
                {id: 1, title: 'Пост о JavaScript', body: 'JavaScript универсальный язык'},
                {id: 2, title: 'Пост о Vue', body: 'Vue - это JavaScript фреймворк'},
                {id: 3, title: 'Пост о React', body: 'React - это JavaScript фреймворк'},
                {id: 4, title: 'Пост о Angular', body: 'Angular - это JavaScript фреймворк'},
                {id: 5, title: 'Пост о Node', body: 'Node - это JavaScript фреймворк'}
            ],
            title: '',
            body: '',
        }
    },
    methods: {
        create_post(event){
            const new_post = {
                id: Date.now(),
                title: this.title,
                body: this.body,
            }
            this.posts.push(new_post)
            this.title = ''
            this.body = ''
        },
    }
}
</script>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: boeder-box;
}

.app{
    padding: 20px;
}

.post {
    border: 2px solid #000;
    padding: 15px;
    margin-top: 15px;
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

.btn {
    padding: 10px 15px;
    margin-top: 15px;
    align-self: flex-end;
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