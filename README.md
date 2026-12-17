<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
MY IDOL · FOUR
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  :root{
    --bg:#0b0b0d;
    --bg2:#141418;
    --card:#1a1a1f;
    --line:#26262c;
    --text:#f1f1f1;
    --muted:#9a9aa3;
    --accent:#e2b474;
  }
  body{
    font-family: "Helvetica Neue","PingFang SC","Microsoft YaHei",sans-serif;
    background: radial-gradient(1200px 800px at 20% 0%, #1c1a22 0%, transparent 60%),
                radial-gradient(900px 700px at 100% 100%, #241a20 0%, transparent 55%),
                var(--bg);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* 顶部导航 */
  .topbar{
    position: fixed; top:0; left:0; right:0; z-index:50;
    display:flex; align-items:center; justify-content:space-between;
    padding: 18px 32px;
    background: linear-gradient(180deg, rgba(11,11,13,.88), rgba(11,11,13,.2));
    backdrop-filter: blur(10px);
    border-bottom: 1px solid var(--line);
  }
  .logo{ font-weight: 700; letter-spacing: 4px; font-size: 14px; }
  .logo span{ color: var(--accent); }
  .nav a{
    color: var(--muted); text-decoration:none; margin-left:22px;
    font-size: 13px; letter-spacing: 2px; transition:.3s;
  }
  .nav a:hover{ color: var(--text); }

  /* 首页四宫格 纯英文标题 */
  .home{
    min-height: 100vh;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1px;
    background: var(--line);
    padding-top: 64px;
  }
  .idol-card{
    position: relative;
    overflow: hidden;
    cursor: pointer;
    background: var(--bg2);
    aspect-ratio: 3/4;
  }
  .idol-card img{
    width: 100%; height: 100%; object-fit: cover;
    filter: grayscale(100%) contrast(1.05);
    transition: transform .8s ease, filter .6s ease, opacity .6s ease;
  }
  .idol-card:hover img{ transform: scale(1.06); filter: grayscale(0%) contrast(1.1); }
  .idol-card .cover{
    position: absolute; inset: 0;
    background: linear-gradient(180deg, rgba(0,0,0,0) 40%, rgba(0,0,0,.75) 100%);
    display:flex; flex-direction:column; justify-content:flex-end;
    padding: 24px;
    transition: .4s;
  }
  .idol-card:hover .cover{ background: linear-gradient(180deg, rgba(0,0,0,0) 20%, rgba(0,0,0,.55) 100%); }
  .idol-card h2{ font-size: 22px; letter-spacing: 6px; margin-bottom: 6px; }
  .idol-card p{ color: var(--muted); font-size: 13px; letter-spacing: 3px; }
  .idol-card .num{
    position: absolute; top: 18px; left: 22px;
    font-size: 12px; color: var(--muted); letter-spacing: 4px;
  }

  /* 个人页 */
  .profile{
    display: none;
    min-height: 100vh;
    padding: 120px 40px 80px;
    max-width: 1200px;
    margin: 0 auto;
  }
  .profile.active{ display: block; }
  .back{
    position: fixed; top: 80px; left: 32px; z-index:40;
    color: var(--muted); text-decoration:none; font-size:13px;
    letter-spacing:3px; border:1px solid var(--line);
    padding: 8px 14px; border-radius:999px; background:rgba(20,20,24,.6);
    transition:.3s;
  }
  .back:hover{ color: var(--text); border-color: var(--accent); }

  .hero{
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 60px; align-items: center;
    margin-bottom: 80px;
  }
  .hero-img{
    aspect-ratio: 4/5;
    border-radius: 20px;
    overflow: hidden;
    background: var(--bg2);
    border: 1px solid var(--line);
    box-shadow: 0 30px 60px rgba(0,0,0,.35);
  }
  .hero-img img{ width:100%; height:100%; object-fit:cover; }
  .hero-text .label{
    color: var(--accent); font-size: 12px; letter-spacing: 6px; margin-bottom: 14px;
  }
  .hero-text h1{
    font-size: 54px; letter-spacing: 12px; margin-bottom: 18px;
  }
  .hero-text .en{
    color: var(--muted); font-size: 20px; letter-spacing: 4px; margin-bottom: 28px;
  }
  .hero-text .quote{
    font-size: 16px; line-height: 1.9; color: var(--text);
    padding-left: 18px; border-left: 2px solid var(--accent);
  }

  /* 资料卡 */
  .info-grid{
    display: grid; grid-template-columns: repeat(2, 1fr);
    gap: 18px; margin-top: 36px;
  }
  .info-item{
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 16px;
    padding: 18px 20px;
  }
  .info-item .k{ font-size: 11px; color: var(--muted); letter-spacing: 3px; margin-bottom: 8px; }
  .info-item .v{ font-size: 15px; }

  /* 团介绍 */
  .group-section{
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 24px;
    padding: 40px;
    margin-bottom: 60px;
  }
  .group-section h3{
    font-size: 11px; color: var(--accent); letter-spacing: 6px; margin-bottom: 16px;
  }
  .group-wrap{
    display: grid; grid-template-columns: 1fr 1fr; gap: 30px; align-items:center;
  }
  .group-img{
    aspect-ratio: 4/3;
    border-radius: 16px;
    overflow: hidden;
    background: var(--bg2);
    border: 1px solid var(--line);
  }
  .group-img img{ width:100%; height:100%; object-fit:cover; }
  .group-text h4{ font-size: 24px; margin-bottom: 14px; letter-spacing: 4px; }
  .group-text p{ color: var(--muted); line-height: 1.9; font-size: 14px; }

  /* ABOUT / WORKS */
  .block{ margin-bottom: 60px; }
  .block h3{
    font-size: 11px; color: var(--accent); letter-spacing: 6px; margin-bottom: 20px;
  }
  .about-text{
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 20px;
    padding: 30px;
    line-height: 2;
    font-size: 15px;
  }
  .about-text p{ margin-bottom: 14px; color: var(--text); }
  .about-text p:last-child{ margin-bottom: 0; }

  .works{
    display: grid; grid-template-columns: repeat(2, 1fr); gap: 14px;
  }
  .work{
    background: var(--card);
    border: 1px solid var(--line);
    border-radius: 14px;
    padding: 16px 20px;
    display:flex; justify-content:space-between; align-items:center;
    transition:.3s;
  }
  .work:hover{ border-color: var(--accent); transform: translateY(-2px); }
  .work .y{ color: var(--accent); font-size: 13px; letter-spacing: 3px; }
  .work .t{ font-size: 15px; }

  /* 个人语录标题修改为 名字·WORDS */
  .footer-title{
    text-align: center;
    color: var(--accent);
    font-size: 14px;
    letter-spacing: 4px;
    margin: 80px 0 12px;
  }
  .footer-note{
    text-align: center;
    color: var(--muted);
    font-size: 13px;
    line-height: 2;
    margin-bottom: 40px;
  }
  .next{
    display: block;
    width: fit-content;
    margin: 0 auto;
    padding: 14px 36px;
    border: 1px solid var(--line);
    border-radius: 999px;
    color: var(--text);
    text-decoration: none;
    letter-spacing: 4px;
    font-size: 13px;
    transition:.3s;
  }
  .next:hover{ border-color: var(--accent); background: var(--accent); color: #111; }

  /* 响应式 */
  @media (max-width: 900px){
    .home{ grid-template-columns: repeat(2, 1fr); }
    .hero{ grid-template-columns: 1fr; }
    .group-wrap{ grid-template-columns: 1fr; }
    .info-grid{ grid-template-columns: 1fr; }
    .works{ grid-template-columns: 1fr; }
    .topbar{ padding: 14px 18px; }
    .nav a{ margin-left: 14px; font-size: 12px; }
    .hero-text h1{ font-size: 40px; }
  }
  @media (max-width: 520px){
    .home{ grid-template-columns: 1fr 1fr; }
    .profile{ padding: 100px 18px 60px; }
  }
</style>
</head>
<body>

<!-- 顶部导航 -->
<div class="topbar">
  <div class="logo">MY <span>IDOL</span> · FOUR</div>
  <div class="nav">
    <a href="#" onclick="showHome(event)">HOME</a>
    <a href="#karina">KARINA</a>
    <a href="#jungwon">JUNGWON</a>
    <a href="#leehan">LEEHAN</a>
    <a href="#shotaro">SHOTARO</a>
  </div>
</div>

<!-- 首页四宫格（纯英文） -->
<div class="home" id="home">

  <div class="idol-card" onclick="goProfile('karina')">
    <span class="num">01</span>
    <img src="https://picsum.photos/id/1027/800/1000" alt="柳智敏" />
    <div class="cover">
      <h2>KARINA</h2>
      <p>AESPA · LEADER</p>
    </div>
  </div>

  <div class="idol-card" onclick="goProfile('jungwon')">
    <span class="num">02</span>
    <img src="message_64563524760710402_user_upload_img_2" alt="梁祯元" />
    <div class="cover">
      <h2>JUNGWON</h2>
      <p>ENHYPEN · LEADER</p>
    </div>
  </div>

  <div class="idol-card" onclick="goProfile('leehan')">
    <span class="num">03</span>
    <img src="message_64563524760710402_user_upload_img_3" alt="金桐儇" />
    <div class="cover">
      <h2>LEEHAN</h2>
      <p>BOYNEXTDOOR · VOCAL</p>
    </div>
  </div>

  <div class="idol-card" onclick="goProfile('shotaro')">
    <span class="num">04</span>
    <img src="message_64563524760710402_user_upload_img_1" alt="大崎将太郎" />
    <div class="cover">
      <h2>SHOTARO</h2>
      <p>RIIZE · DANCER</p>
    </div>
  </div>

</div>

<!-- 柳智敏 最终版 -->
<section class="profile" id="karina">
  <a href="#" class="back" onclick="showHome(event)">← HOME</a>
  <div class="hero">
    <div class="hero-img">
      <img src="https://picsum.photos/id/1027/900/1200" alt="柳智敏" />
    </div>
    <div class="hero-text">
      <div class="label">01 · PROFILE</div>
      <h1>柳智敏</h1>
      <div class="en">KARINA</div>
      <p class="quote">改变审美的蛇系颜值开山鼻祖，当之无愧引领潮流的五代第一女爱豆。</p>
      <div class="info-grid">
        <div class="info-item"><div class="k">GROUP</div><div class="v">aespa</div></div>
        <div class="info-item"><div class="k">POSITION</div><div class="v">队长 / 主舞 / 门面 / ACE</div></div>
        <div class="info-item"><div class="k">DEBUT</div><div class="v">2020.11.17</div></div>
        <div class="info-item"><div class="k">DEBUT SONG</div><div class="v">Black Mamba</div></div>
      </div>
    </div>
  </div>

  <div class="group-section">
    <h3>GROUP · AESPA</h3>
    <div class="group-wrap">
      <div class="group-img">
        <img src="image_search_1797489400270_0" alt="aespa 团照" />
      </div>
      <div class="group-text">
        <h4>aespa</h4>
        <p>aespa 是 SM Entertainment 于 2020 年推出的四人女子组合，由 Karina、Winter、Giselle、Ningning 组成。团体以“现实成员与 AI 化身互动”的概念展开，音乐风格融合流行、舞曲、Hip-hop 与电子元素，代表作包括《Black Mamba》《Next Level》《Savage》《Spicy》《Whiplash》等。</p>
      </div>
    </div>
  </div>

  <div class="block">
    <h3>ABOUT</h3>
    <div class="about-text">
      <p>柳智敏在成为 aespa 队长之前，已经是ins上小有名气的网红，在学校里人气也很高。2020 年 11 月，aespa 以《Black Mamba》出道，虚拟世界观的设定加上极具攻击性的舞台，让她几乎是在一夜之间被记住。</p>
      <p>她的舞台气质和她的脸一样，非常具有攻击性，和她的蛇塑十分契合。</p>
      <p>但在私下里，她是性格活泼开朗的大姐姐，真诚又善良，甚至是为了逗笑粉丝不惜扮傻的人。很多人说，柳智敏最吸引人的就是她的反差感。</p>
    </div>
  </div>

  <div class="block">
    <h3>WORKS</h3>
    <div class="works">
      <div class="work"><span class="y">2020</span><span class="t">Black Mamba</span></div>
      <div class="work"><span class="y">2021</span><span class="t">Next Level</span></div>
      <div class="work"><span class="y">2021</span><span class="t">Savage</span></div>
      <div class="work"><span class="y">2023</span><span class="t">Spicy</span></div>
      <div class="work"><span class="y">2023</span><span class="t">Drama</span></div>
      <div class="work"><span class="y">2024</span><span class="t">Whiplash</span></div>
    </div>
  </div>

  <div class="footer-title">柳智敏 · WORDS</div>
  <div class="footer-note">“我是柳智敏。我不会屈服，一边挨打一边走路。”</div>
  <a href="#jungwon" class="next" onclick="goProfile('jungwon')">NEXT · JUNGWON</a>
</section>

<!-- 梁祯元 最终版 -->
<section class="profile" id="jungwon">
  <a href="#" class="back" onclick="showHome(event)">← HOME</a>
  <div class="hero">
    <div class="hero-img">
      <img src="message_64563524760710402_user_upload_img_2" alt="梁祯元" />
    </div>
    <div class="hero-text">
      <div class="label">02 · PROFILE</div>
      <h1>梁祯元</h1>
      <div class="en">JUNGWON</div>
      <p class="quote">Kpop现役最小队长，“梁帝”的称号实至名归。</p>
      <div class="info-grid">
        <div class="info-item"><div class="k">GROUP</div><div class="v">ENHYPEN</div></div>
        <div class="info-item"><div class="k">POSITION</div><div class="v">队长 / 舞担</div></div>
        <div class="info-item"><div class="k">DEBUT</div><div class="v">2020.11.30</div></div>
        <div class="info-item"><div class="k">DEBUT SONG</div><div class="v">Given-Taken</div></div>
      </div>
    </div>
  </div>

  <div class="group-section">
    <h3>GROUP · ENHYPEN</h3>
    <div class="group-wrap">
      <div class="group-img">
        <img src="image_search_1797489400297_0" alt="ENHYPEN 团照" />
      </div>
      <div class="group-text">
        <h4>ENHYPEN</h4>
        <p>ENHYPEN 是 HYBE 与 CJ ENM 通过选秀节目《I-LAND》推出的七人男子组合，由梁祯元、李羲承、朴综星、沈载伦、金善禹、西村力、朴成训组成。团体以“通过命运连接的少年们”为核心概念，音乐融合流行、嘻哈、摇滚与表演型舞曲，代表作包括《Given-Taken》《Drunk-Dazed》《Tamed-Dashed》《Future Perfect》《Bite Me》等。</p>
      </div>
    </div>
  </div>

  <div class="block">
    <h3>ABOUT</h3>
    <div class="about-text">
      <p>梁祯元是通过选秀节目《I-LAND》被看见的。节目里他是年纪小的那一批，却在最后以队长的身份站到了 ENHYPEN 的中心——这在偶像团体里并不常见。</p>
      <p>他被称为“符曲水印”，正是因为他的声音是在团体里最容易被认出来的那一种：偏细、偏亮，仿佛自带电音。他跳舞的风格是粉身碎骨，就算“死”在舞台上也在所不惜。</p>
      <p>作为队长也作为队内第二小的弟弟，他身上背着怎样的重担不言而喻。但祯元的能力与内核足够强大，他成功地引领着团队走在上坡路。</p>
    </div>
  </div>

  <div class="block">
    <h3>WORKS</h3>
    <div class="works">
      <div class="work"><span class="y">2020</span><span class="t">Given-Taken</span></div>
      <div class="work"><span class="y">2021</span><span class="t">Drunk-Dazed</span></div>
      <div class="work"><span class="y">2021</span><span class="t">Tamed-Dashed</span></div>
      <div class="work"><span class="y">2022</span><span class="t">Future Perfect</span></div>
      <div class="work"><span class="y">2023</span><span class="t">Bite Me</span></div>
      <div class="work"><span class="y">2024</span><span class="t">No Doubt</span></div>
    </div>
  </div>

  <div class="footer-title">梁祯元 · WORDS</div>
  <div class="footer-note">“祈祷的话，最先听到的是我。神要怎么帮我，都是我自己做到的。”</div>
  <a href="#leehan" class="next" onclick="goProfile('leehan')">NEXT · LEEHAN</a>
</section>

<!-- 金桐儇 最终版 -->
<section class="profile" id="leehan">
  <a href="#" class="back" onclick="showHome(event)">← HOME</a>
  <div class="hero">
    <div class="hero-img">
      <img src="message_64563524760710402_user_upload_img_3" alt="金桐儇" />
    </div>
    <div class="hero-text">
      <div class="label">03 · PROFILE</div>
      <h1>金桐儇</h1>
      <div class="en">LEEHAN</div>
      <p class="quote">四次元王子，即拥有漂亮的脸蛋也拥有漂亮的心。</p>
      <div class="info-grid">
        <div class="info-item"><div class="k">GROUP</div><div class="v">BOYNEXTDOOR</div></div>
        <div class="info-item"><div class="k">POSITION</div><div class="v">主唱 / 门面</div></div>
        <div class="info-item"><div class="k">HOMETOWN</div><div class="v">韩国 釜山</div></div>
        <div class="info-item"><div class="k">DEBUT</div><div class="v">2023.05.30</div></div>
      </div>
    </div>
  </div>

  <div class="group-section">
    <h3>GROUP · BOYNEXTDOOR</h3>
    <div class="group-wrap">
      <div class="group-img">
        <img src="image_search_1797489400272_0" alt="BOYNEXTDOOR 团照" />
      </div>
      <div class="group-text">
        <h4>BOYNEXTDOOR</h4>
        <p>BOYNEXTDOOR 是 KOZ Entertainment 于 2023 年推出的六人男子组合，由明宰铉、李相赫、金桐儇、朴成淏、李灿荣、汉东旼组成。团体由知名制作人ZICO主导打造，以“贴近青春日常的邻家少年”为核心定位，曲风清新治愈、青春感十足，代表作包括《But I Like You》《One and Only》《Serenade》《Why..》《Earth, Wind & Fire》等。</p>
      </div>
    </div>
  </div>

  <div class="block">
    <h3>ABOUT</h3>
    <div class="about-text">
      <p>BOYNEXTDOOR 出道时最被讨论的一点，是背后站着 ZICO。这个由他主导制作的团体，从概念到音乐都带着一种「隔壁邻居家的男孩」的亲切感，而金桐儇是里面最安静的那一个。</p>
      <p>他的长相鲜明锋利，任谁看了都会觉得是大帅哥的程度。这种顶级骨相在如今的kpop中十分稀缺。六代男爱豆颜值评比中总有一句话：流水的六颜一，铁打的金桐儇。</p>
      <p>他拥有一个独特的爱好——养鱼，他养过很多漂亮的奇特的小鱼，也了解很多海洋知识，堪比鱼类百科。桐儇有时盯着鱼缸，一坐就能坐好久。</p>
    </div>
  </div>

  <div class="block">
    <h3>WORKS</h3>
    <div class="works">
      <div class="work"><span class="y">2023</span><span class="t">But I Like You</span></div>
      <div class="work"><span class="y">2023</span><span class="t">One and Only</span></div>
      <div class="work"><span class="y">2023</span><span class="t">Serenade</span></div>
      <div class="work"><span class="y">2023</span><span class="t">Why..</span></div>
      <div class="work"><span class="y">2024</span><span class="t">Earth, Wind & Fire</span></div>
      <div class="work"><span class="y">2024</span><span class="t">Our</span></div>
    </div>
  </div>

  <div class="footer-title">金桐儇 · WORDS</div>
  <div class="footer-note">“与其一直去追逐那些我无法掌控的东西，倒不如在我力所能及的范围内尽力做到最好。”</div>
  <a href="#shotaro" class="next" onclick="goProfile('shotaro')">NEXT · SHOTARO</a>
</section>

<!-- 大崎将太郎 最终版 -->
<section class="profile" id="shotaro">
  <a href="#" class="back" onclick="showHome(event)">← HOME</a>
  <div class="hero">
    <div class="hero-img">
      <img src="message_64563524760710402_user_upload_img_1" alt="大崎将太郎" />
    </div>
    <div class="hero-text">
      <div class="label">04 · PROFILE</div>
      <h1>大崎将太郎</h1>
      <div class="en">SHOTARO</div>
      <p class="quote">Kpop现役不分代最强舞者之一，动作精准到每一帧都是标准答案。</p>
      <div class="info-grid">
        <div class="info-item"><div class="k">GROUP</div><div class="v">RIIZE</div></div>
        <div class="info-item"><div class="k">POSITION</div><div class="v">主舞 / Rapper</div></div>
        <div class="info-item"><div class="k">HOMETOWN</div><div class="v">日本 神奈川</div></div>
        <div class="info-item"><div class="k">DEBUT</div><div class="v">2022.09.04</div></div>
      </div>
    </div>
  </div>

  <div class="group-section">
    <h3>GROUP · RIIZE</h3>
    <div class="group-wrap">
      <div class="group-img">
        <img src="image_search_1797489400284_0" alt="RIIZE 团照" />
      </div>
      <div class="group-text">
        <h4>RIIZE</h4>
        <p>RIIZE 是 SM Entertainment 于 2022 年推出的男子组合，团体概念为“Realize”，主打真实、治愈、青春的风格。音乐涵盖流行、舞曲、R&B、Hip-hop等多种风格，舞台实力出众，代表作有《Get A Guitar》《Memories》《Love 119》《Siren》《Boom Boom Bass》等。</p>
      </div>
    </div>
  </div>

  <div class="block">
    <h3>ABOUT</h3>
    <div class="about-text">
      <p>大崎将太郎曾经是SM旗下男团NCT的空降大舞担。空降，意味着原团的一切都要发生改变，很多粉丝都极其不满。可当将太郎出道舞台一出，所有质疑的声音都消失了，折服在他的舞姿里。后来，他2023 年随 RIIZE 重新出道，以《Get A Guitar》站到了新的起点。</p>
      <p>他从小就开始学舞，涉猎范围之广泛，跳什么舞种都能跳得很好。每一个关节的方向、每一次重心转移都能被看见，动作和动作之间没有模糊的过渡。这种干净，是日复一日用汗水和苦痛堆砌出来的。</p>
      <p>在团体里他很爱笑，也很爱照顾人，是那种主动去化解尴尬气氛的角色。反差在于：上台就变成了舞蹈大魔王。</p>
    </div>
  </div>

  <div class="block">
    <h3>WORKS</h3>
    <div class="works">
      <div class="work"><span class="y">2022</span><span class="t">Get A Guitar</span></div>
      <div class="work"><span class="y">2022</span><span class="t">Memories</span></div>
      <div class="work"><span class="y">2024</span><span class="t">Love 119</span></div>
      <div class="work"><span class="y">2024</span><span class="t">Siren</span></div>
      <div class="work"><span class="y">2024</span><span class="t">Boom Boom Bass</span></div>
      <div class="work"><span class="y">2025</span><span class="t">Hug Me</span></div>
    </div>
  </div>

  <div class="footer-title">大崎将太郎 · WORDS</div>
  <div class="footer-note">“只有在好好爱自己的时候，才可以不遗余力地去爱别人。”</div>
  <a href="#karina" class="next" onclick="goProfile('karina')">BACK · KARINA</a>
</section>

<script>
  function showHome(e){
    if(e) e.preventDefault();
    document.getElementById('home').style.display = 'grid';
    document.querySelectorAll('.profile').forEach(p=>p.classList.remove('active'));
    window.scrollTo({top:0, behavior:'smooth'});
    history.replaceState(null, '', '#');
  }

  function goProfile(id){
    document.getElementById('home').style.display = 'none';
    document.querySelectorAll('.profile').forEach(p=>p.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    window.scrollTo({top:0, behavior:'smooth'});
  }

  window.addEventListener('load', ()=>{
    const hash = location.hash.replace('#','');
    if(['karina','jungwon','leehan','shotaro'].includes(hash)){
      goProfile(hash);
    }
  });
</script>

</body>
</html>
