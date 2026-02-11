<template>
    <div class="app">
        <post-form @create="create_post"/>
        <post-list 
        :posts="posts"
        />
    </div>
</template>

<script>

import PostForm from './conponents/PostForm.vue';
import PostList from './conponents/PostList.vue';

export default {
    components: {
        PostForm, PostList
    },
    data() {
        return{
            posts: [
                {id: 1, title: 'Пост о JavaScript', body: 'JavaScript универсальный язык'},
                {id: 2, title: 'Пост о Vue', body: 'Vue - это JavaScript фреймворк'},
                {id: 3, title: 'Пост о React', body: 'React - это JavaScript фреймворк'},
                {id: 4, title: 'Пост о Angular', body: 'Angular - это JavaScript фреймворк'},
                {id: 5, title: 'Пост о Node', body: 'Node - это JavaScript фреймворк'}
            ],
        }
    },
    methods: {
        create_post(post){
            this.posts.push(post)
        },
    }
}
</script>

<style>

</style>