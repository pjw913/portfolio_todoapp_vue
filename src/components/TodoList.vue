<template>
  <div class="todo">
    <h1> Todo List </h1>
    <input type="text" 
      v-model="newTodo" 
      @keyup.enter="addTodo" 
      placeholder="새로운 할 일 추가해보세요." />
    <ul>
      <TodoItem v-for="(todo,index) in todos" :key="todo" 
    :todo="todo"  @remove="removeTodo(index)"/>
    </ul>
  </div>
</template>
<script>
  import TodoItem from './TodoItem';
  export default{
    components:{
      TodoItem
    },
    data(){
      return{
        newTodo:'',
        todos:[]
      }
    },
    created(){
      const saveTodos = localStorage.getItem('todos');
      if( saveTodos ){
        this.todos = JSON.parse( saveTodos );
      }
    },
    methods:{
      addTodo(){
        if(this.newTodo.trim()){
          this.todos.push( this.newTodo.trim() );
          this.newTodo='';
          this.saveTodos();
        }
      },
      removeTodo(index){
        this.todos.splice(index,1);
        this.saveTodos();
      },
      saveTodos(){
        localStorage.setItem('todos', JSON.stringify(this.todos));
        //sessionStorage
      }
    }
  }
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');
@font-face {
    font-family: 'GmarketSansMedium';
    src: url('https://fastly.jsdelivr.net/gh/projectnoonnu/noonfonts_2001@1.1/GmarketSansMedium.woff') format('woff');
    font-weight: normal;
    font-style: normal;
}

  .todo{
    width: 500px; height: 600px; border: 2px solid#42A5F5; margin: 30px auto; border-radius: 15px; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
  }
  h1{
    font-family: 'Poppins'; font-weight: 600; font-size: 32px !important;
  }
  input{
    width: 250px; height: 30px; padding-left: 15px; font-size: 14px; border: 2px solid 	#34495E;
  }
  input::placeholder{
    font-family: 'GmarketSansMedium', sans-serif !important; font-weight: 500;
  }
  ul{ 
    list-style: none; width: 300px; display: flex; flex-direction: column; align-items: center; margin: 20px auto; padding: 0;
    gap: 20px;
  }
  li{
    font-family: 'GmarketSansMedium', sans-serif !important; width: 250px; height: 40px; border: 2px solid #000080; line-height: 40px; border-radius: 15px;
    box-shadow: 0 2px 4px rgba(0, 0, 128, 0.4); display: flex; gap: 100px; padding-left: 15px; justify-content: space-between; padding-right: 15px;
  }
  li > button{
    border: 0px none; background: transparent; cursor: pointer; font-size: 28px; color: #0077ce;
  }
</style>