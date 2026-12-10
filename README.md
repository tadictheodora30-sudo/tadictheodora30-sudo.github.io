<!DOCTYPE html>
<html lang="en">

<head>

  <style>
    ::selection {
    background-color: hwb(0 0% 50%); /* highlight box color */
    color: white;           /* text color while highlighted */
    }
  @font-face {
    font-family: 'Column';
    src: url('Column.ttf');
  } 
    @font-face {
    font-family: 'Dharma';
    src: url('dharma.otf');
  }
    
@font-face {
    font-family: 'Column';
    src: url('Column.ttf');
}
    
@font-face {
    font-family: 'findit';
    src: url('FoundersGrotesk-Regular.otf');
}
     @font-face {
    font-family: 'Paceon';
    src: url('Paceon.ttf');
  }

         @font-face {
    font-family: 'Might';
    src: url('Might.ttf');
  }
    
    .nav-dropdown {
    position: relative;
    display: inline-block;
  }

  .nav-dropdown summary {
    list-style: none;
    cursor: pointer;
    color: white;
    font-size: 18px;
    user-select: none;
  }

  .nav-dropdown summary
    ::-webkit-details-marker {
    display: none;
  }

  .nav-dropdown-menu {
    position: absolute;
    top: 100%;
    left: 0;
    margin-top: 10px;
    background-color: white;
    border: 1px solid #ddd;
    min-width: 170px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    z-index: 100;
  }

  .nav-dropdown-menu a {
    display: block;
    padding: 12px 18px;
    color: black;
    text-decoration: none;
    font-size: 16px;
    }

  .nav-dropdown-menu a:hover {
    background-color: #f4f4f4;
    color: #800000;
  }   @media (max-width: 900px) {
    .navbar {
      flex-wrap: wrap;
      gap: 35px!important;}

    .hero-title {
      font-size: 64px !important;
      border-bottom-width: 4px !important;
      font-size: 160px !important;
    }

    .hero {
      min-height: 450px !important;
      max-height: 500px  !important;
      padding: 40px 6% !important;
      background-position: right center !important;
    }
  }
</style>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Antonio:wght@100..700&family=Archivo:ital,wght@0,100..900;1,100..900&family=Chivo:ital,wght@0,100..900;1,100..900&family=Jost:ital,wght@0,100..900;1,100..900&family=Montserrat:ital,wght@0,100..900;1,100..900&family=Roboto:ital,wght@0,100..900;1,100..900&family=Schibsted+Grotesk:ital,wght@0,400..900;1,400..900&display=swap" rel="stylesheet">
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
  
</head> 
 
  <body style="margin: 0;">
 
  <nav class="navbar" style="display: flex; align-items: center; justify-content: space-between; padding: 15px 15% 15px 6%;; background-color: black; font-family: 'Space Grotesk', sans-serif;">

    <a href="Moje html.html">
      <img src="dal.png" alt="Home" style="height: 100px; display: block;">
    </a>

    <details class="nav-dropdown">
      <summary>Articles <span style="font-size: 12px; margin-left: 4px; color: white;">&#9662;</span></summary>
      <div class="nav-dropdown-menu">
        <a href="philosophy.html">Philosophy</a>
        <a href="Biology.html">Biology</a>
        <a href="History.html">History</a>
      </div>
    </details>

    <details class="nav-dropdown">
      <summary>Issues archive <span style="font-size: 12px; margin-left: 4px;">&#9662;</span></summary>
      <div class="nav-dropdown-menu">
        <a href="2026.html">2026</a>
      </div>
    </details>

    <a href="About.html" style="color: white; text-decoration: none; font-size: 18px;">About</a>
</nav>

<section class= "hero" style="
  background-image: url('uvod.jpg');
  background-size: contain; 
  background-color: black;
  background-repeat: no-repeat;
  background-position: 80% center;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  padding: 60px 10%;
  min-height: 450px;
">

  <div style="text-align: left;">
    
    <h1 class= "hero-title" style= "
      font-family: 'Might', sans-serif;
      font-size: 220px;
      font-weight: normal;
      font-stretch: normal;
      line-height: 1;
      color: #800000;
      margin: 0 0 32px 0;
      text-transform: uppercase;
      border-bottom: 3px solid white; padding-bottom: 0px;
    ">
      NEW<br>ISSUE
    </h1>

    <a href="Abortion.html" style="
      display: block; width: fit-content; margin: 0 auto;
      background-color: #800000;
      color: white;
      font-family: 'Schibsted Grotesk', sans-serif;
      font-size: 24px;
      font-weight:regular;
      text-decoration: none;
      padding: 15px 60px;">
      View
    </a>
    
  </div>

</section>

<div style="padding: 20px 5%;">
  
<div style="display: flex; align-items: center; gap: 16px; margin: 20px 0 30px 0;">

  <h1 style="color: #000000; font-size: 30px; font-family: 'Space Grotesk', sans-serif; font-weight: normal; letter-spacing: 3px; text-transform: lowercase; margin: 0; line-height: 1; white-space: nowrap;">
     | RECENT ARTICLES
  </h1>

</div>
  
<div style="text-align: center;">
  
<img src="mozek 2.png" class="center-img">
  <style>
  .center-img {
    display: block;
    margin-inline: auto;
    height: 340px;
  }
    
    
</style>
<div style="width: fit-content; margin: 10px auto 0 auto; text-align: left;">
  
   <p style= "font-family: Dharma; font-size: 100px; color: #800000; margin: 0px 0px 2px auto; line-height: 0.9;">Consciousness </p>
  <a href="Consciousness.html" style="color: #111; font-family: 'Archivo', sans-serif; text-align:justify; display: block; width: 0; min-width: 100%;font-size: 12px; font-weight: regular; text-decoration: none; padding-bottom: 0px; display: block; margin: 0px auto 0px auto;">
    Consciousness is the greatest mystery of the universe. How come can chemicals be arranged in such a way that they become aware of themselves? It stands and is at the root cause of every other mystery, because it is the origin. There has been many attempts to explain it, ranging from dualism to panpsychism, all of which we will cover today. 
  </a>
    <a href="Consciousness.html" style="
  display: inline-block;
  background-color: #800000;
  color: white;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 18px;
  font-weight: regular;
  text-decoration: none;
  padding: 5px 5px;
  margin-top: 10px;  
">
  Read article
    </a>
</div>
</div>
<div  class="article-card" style="display: flex; align-items: stretch; gap: 24px;margin-top: 70px;">

  <a href="Abortion.html">
    <img src="abortion.jpg" alt="Protestors" style="height: 170px; display:block;">
  </a>
<div style="display: flex; flex-direction: column; justify-content: space-between; align-items: flex-start">
  <h2 style="font-family: 'Dharma', sans-serif; font-size: 40px; margin: -4px 0 8px 0;line-height: 0.9; color: #800000;padding-bottom:0px; font-weight: 500; font-stretch: 75%;
      ">
      Abortion or not?
  </h2>

  
  <a href="Abortion.html" style="color: #111; font-family: 'Archivo', sans-serif; font-size: 12px; font-weight: regular; text-decoration: none; padding-bottom: 0px;">
    The abortion debate can be viewed from multiple
scientific viewpoints <br> and that
is why it is a complicated one. It is difficult to determine which <br> perspective is
the morally correct one because there are so many and <br> it ultimately
comes down to one´s priorities. <br> We are going to go through some of them today 
and consider <br> their weaknesses as well strenghts.
  </a>
  <a href="Abortion.html" style="
  display: inline-block;
  background-color: #800000;
  color: white;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 18px;
  font-weight: regular;
  text-decoration: none;
  padding: 5px 5px;
  margin-top: 4px;  
">
  Read article
  </a>
</div>
</div>

  <div  class="article-card" style="display: flex; align-items: stretch; gap: 24px;margin-top: 70px;">

  <a href="Abortion.html">
    <img src="Kelp.jpg" alt="Protestors" style="height: 170px; display:block;">
  </a>
<div style="display: flex; flex-direction: column; justify-content: space-between; align-items: flex-start">
  <h2 style="font-family: 'Dharma', sans-serif; font-size: 40px; margin: -4px 0 8px 0;line-height: 0.9; color: #800000;padding-bottom:0px; font-weight: 500; font-stretch: 75%;
      ">
      Kelp forests
  </h2>

  
  <a href="Kelp forests.html" style="color: #111; font-family: 'Archivo', sans-serif; font-size: 12px; font-weight: regular; text-decoration: none; padding-bottom: 0px;">
    Situated at the deepest of ocean and sea
bottoms, kelp forests do not <br> only offer beautiful natural sight to witness but they also play a huge<br> role in the underwater ecosystem. <br> However, global warming has caused a significant decline in kelp <br> forests by raising ocean temperatures. <br> Let's dive right in! (pun intended :))
  </a>
  <a href="Kelp forests.html" style="
  display: inline-block;
  background-color: #800000;
  color: white;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 18px;
  font-weight: regular;
  text-decoration: none;
  padding: 5px 5px;
  margin-top: 4px;  
">
  Read article
  </a>
</div>
  </div>

  <div  class="article-card" style="display: flex; align-items: stretch; gap: 24px;margin-top: 70px;">

  <a href="Abortion.html">
    <img src="Persian empire.jpg" alt="Protestors" style="height: 170px; display:block;">
  </a>
<div style="display: flex; flex-direction: column; justify-content: space-between; align-items: flex-start">
  <h2 style="font-family: 'Dharma', sans-serif; font-size: 40px; margin: -4px 0 8px 0;line-height: 0.9; color: #800000;padding-bottom:0px; font-weight: 500; font-stretch: 75%;
      ">
      Persian empire
  </h2>

  
  <a href="Persian empire.html" style="color: #111; font-family: 'Archivo', sans-serif; font-size: 12px; font-weight: regular; text-decoration: none; padding-bottom: 0px;">
    Persian empire is considered as the largest empire of the ancient world, with its <br> area once covering 5,5 million km². It spanned Asia, Africa and Europe and <br> consisted of population about 40 million people around 480 BC. <br> This topic was selected as Editor's pick, meaning it has been <br> given a special attention.
  </a>
  <a href="Persian empire.html" style="
  display: inline-block;
  background-color: #800000;
  color: white;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 18px;
  font-weight: regular;
  text-decoration: none;
  padding: 5px 5px;
  margin-top: 4px;  
">
  Read article
  </a>
</div>
  </div>
</div>
<script>
  const dropdowns = document.querySelectorAll('.nav-dropdown');

  dropdowns.forEach((dropdown) => {
    dropdown.addEventListener('toggle', () => {
      if (dropdown.open) {
        dropdowns.forEach((other) => {
          if (other !== dropdown) {
            other.removeAttribute('open');
          }
        });
      }
    });
  });
  
</script>
  
  </body>
</html>
