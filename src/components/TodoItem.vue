<template>
  <li>
    {{ todo }} <button @click="handleRemove"> &times; </button>
  </li>
</template>

<script>
  export default {
    props:{
      todo:{
        type:String,
        required:true,
      },
    },
    methods:{
      handleRemove(){
        this.$emit('remove'); 
      }
    }
  }
</script>

<style>
@font-face {
    font-family: 'GmarketSansMedium';
    src: url('https://fastly.jsdelivr.net/gh/projectnoonnu/noonfonts_2001@1.1/GmarketSansMedium.woff') format('woff');
    font-weight: normal;
    font-style: normal;
}

  li{ font-family: 'GmarketSans', sans-serif !important; }
</style>