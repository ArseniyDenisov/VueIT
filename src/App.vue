<script setup>

 </script>

<template>
 
 <body>
  <div class="container">
    <h2 class="first">Залупа</h2>
    <h2 class="second">Залупа</h2>
  </div>
 </body>
 
</template>

<style scoped>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    outline: 0;
    text-decoration: none;
    list-style: none;
    text-transform: capitalize;
    font-family: "Poppins", serif;
    transition: all .3s;
    
}

html {
    font-size: 62.5%;
    overflow-x: hidden;
}

body {
    background-color: #1a1818;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

.container{
  position: relative;
}

h2 {
  position: absolute;
  transform: translate(-50%, -50% );
  font-size: clamp(50px, 10vw, 250px);
  font-weight: 100;
}
   
.first {
  color: transparent;
  -webkit-text-stroke: 2px #1888d8
}

.second {
  color: #1888d8;
  -webkit-text-stroke: 2px #1888d8;
  animation: waves 4s ease-in-out infinite;
}

@keyframes waves {
  0%, 100% {
      clip-path: polygon(
        0% 45%,
        16% 44%,
        33% 50%,
        54% 60%,
        70% 61%,
        84% 59%,
        100% 52%,
        100% 100%,
        0% 100%
      );
  }  
  50% {
    clip-path: polygon(
      0% 60%,
      15% 65%,
      34% 66%,
      51% 62%,
      67% 50%,
      85% 45%,
      100% 46%,
      100% 100%,
      0% 100%
    );
  }
}

</style>
