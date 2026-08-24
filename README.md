<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Florence</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      font-family: Georgia, "Times New Roman", serif;
      background: linear-gradient(135deg, #120008, #3b0017, #17000b);
      color: #fff;
      overflow-x: hidden;
    }

    /* Floating hearts */
    .heart {
      position: fixed;
      bottom: -30px;
      font-size: 20px;
      opacity: 0.7;
      animation: floatUp linear infinite;
      pointer-events: none;
      z-index: 0;
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) rotate(0deg);
        opacity: 0;
      }

      20% {
        opacity: 0.8;
      }

      100% {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
      }
    }

    .container {
      position: relative;
      z-index: 1;
      width: 92%;
      max-width: 750px;
      margin: auto;
      padding: 50px 0;
    }

    /* Opening */
    .opening {
      min-height: 90vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
    }

    .small-text {
      font-size: 14px;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: #ffb6c9;
      margin-bottom: 20px;
    }

    h1 {
      font-size: clamp(45px, 12vw, 90px);
      font-weight: normal;
      color: #fff;
      text-shadow: 0 0 25px rgba(255, 70, 120, 0.6);
      margin-bottom: 15px;
    }

    .subtitle {
      font-size: 19px;
      color: #ffd9e3;
      font-style: italic;
    }

    .scroll {
      margin-top: 70px;
      font-size: 13px;
      letter-spacing: 2px;
      color: #ffb6c9;
      animation: pulse 2s infinite;
    }

    @keyframes pulse {
      50% {
        opacity: 0.35;
      }
    }

    /* Letter */
    .letter {
      background: rgba(255, 255, 255, 0.07);
      border: 1px solid rgba(255, 180, 200, 0.25);
      border-radius: 25px;
      padding: 35px 25px;
      backdrop-filter: blur(12px);
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.45);
      margin-bottom: 50px;
    }

    .letter h2 {
      text-align: center;
      font-size: 30px;
      font-weight: normal;
      margin-bottom: 30px;
      color: #ffb6c9;
    }

    .letter p {
      font-size: 17px;
      line-height: 1.9;
      color: #fcecf1;
      margin-bottom: 22px;
    }

    .love-line {
      text-align: center;
      font-size: 25px !important;
      font-weight: bold;
      color: #ff9fbb !important;
      margin: 35px 0 !important;
      text-shadow: 0 0 15px rgba(255, 80, 130, 0.6);
    }

    .signature {
      text-align: right;
      margin-top: 35px;
      font-size: 21px;
      font-style: italic;
      color: #ffb6c9;
    }

    /* Memories */
    .memories {
      text-align: center;
      padding: 30px 0 70px;
    }

    .memories h2 {
      font
          /* Memories */
    .memories {
      text-align: center;
      padding: 30px 0 70px;
    }

    .memories h2 {
      font-size: 32px;
      font-weight: normal;
      margin-bottom: 15px;
    }

    .memories p {
      color: #e9cbd3;
      line-height: 1.7;
    }

    .photo-placeholder {
      margin-top: 30px;
      border: 2px dashed rgba(255, 180, 200, 0.35);
      border-radius: 20px;
      padding: 50px 20px;
      color: #dcaebb;
      font-style: italic;
    }

    /* Final message */
    .final {
      text-align: center;
      padding: 60px 10px 100px;
    }

    .final .big-heart {
      font-size: 65px;
      animation: heartbeat 1.5s infinite;
      display: block;
      margin-bottom: 25px;
    }

    @keyframes heartbeat {
      0%, 100% {
        transform: scale(1);
      }

      50% {
        transform: scale(1.18);
      }
    }

    .final h2 {
      font-size: 35px;
      font-weight: normal;
      margin-bottom: 20px;
    }

    .final p {
      color: #f4dce3;
      font-size: 17px;
      line-height: 1.8;
    }

    .forever {
      margin-top: 35px;
      color: #ff9fbb;
      font-size: 22px;
      font-style: italic;
    }

    footer {
      text-align: center;
      padding-bottom: 30px;
      color: #8f6572;
      font-size: 12px;
      letter-spacing: 1px;
    }

    @media (max-width: 500px) {
      .container {
        width: 90%;
      }

      .letter {
        padding: 28px 20px;
      }

      .letter p {
        font-size: 16px;
      }

      .love-line {
        font-size: 22px !important;
      }

      .final h2 {
        font-size: 29px;
      }
    }
  </style>
</head>

<body>

  <!-- Floating hearts -->
  <div class="heart" style="left: 8%; animation-duration: 9s;">❤️</div>
  <div class="heart" style="left: 22%; animation-duration: 12s; animation-delay: 2s;">♡</div>
  <div class="heart" style="left: 40%; animation-duration: 10s; animation-delay: 4s;">❤️</div>
  <div class="heart" style="left: 60%; animation-duration: 13s; animation-delay: 1s;">♡</div>
  <div class="heart" style="left: 78%; animation-duration: 11s; animation-delay: 3s;">❤️</div>
  <div class="heart" style="left: 92%; animation-duration: 14s; animation-delay: 5s;">♡</div>


  <div class="container">

    <!-- Opening -->
    <section class="opening">

      <div class="small-text">
        A little something for
      </div>

      <h1>Florence</h1>

      <div class="subtitle">
        From my heart to yours ❤️
      </div>

      <div class="scroll">
        ↓ &nbsp; Keep scrolling &nbsp; ↓
      </div>

    </section>


    <!-- Love Letter -->
    <section class="letter">

      <h2>My Letter To You</h2>

      <p>
        Florence, I’ve honestly wanted to say this for a really long time.
      </p>

      <p>
        Ever since August 11, 2023, you’ve become such an important part of
        my life. From all the cringe TikToks 😂, the funny ones, and especially
        the ones we’d send each other that secretly said things we were too
        shy to say ourselves… I think somewhere along the way, my feelings
        for you became more than just friendship.
      </p>

      <p>
        I never had the courage to tell you because I was scared that
        admitting how I felt would ruin what we had. And when you finally
        found the courage to tell me, I’m sorry I misunderstood what you were
        trying to say. I’ve carried that guilt with me for quite some time,
        wishing I had understood you better.
      </p>

      <p>
        But I don't want fear or misunderstanding to keep me quiet anymore.
      </p>

      <p>
        So here it is, finally, with absolutely no hiding behind jokes or
        TikToks 😂
      </p>

      <p class="love-line">
        I LOVE YOU, FLORENCE. ❤️
      </p>

      <p>
        I don't know exactly what happens after I say this, but I needed you
        to know the truth. You mean so much to me, and no matter what, I'll
        always be grateful that you came into my life.
      </p>

      <div class="signature">
        Yours, FELLY BEN10 ❤️
      </div>

    </section>


    <!-- Memories -->
    <section class="memories">

      <h2>Our Memories</h2>

      <p>
        Some moments deserve to be remembered forever.
      </p>

      <div class="photo-placeholder">
        📸<br><br>
        Our pictures will go here...
        <br>
        <small>I'll add them soon ❤️</small>
      </div>

    </section>


    <!-- Final message -->
    <section class="final">

      <span class="big-heart">❤️</span>

      <h2>One Last Thing...</h2>

      <p>
        No matter how many words I write, they probably won't be enough
        to explain everything I feel.
      </p>

      <p style="margin-top: 20px;">
        But I hope this little page reminds you that somewhere,
        someone is thinking about you and genuinely cares about you.
      </p>

      <div class="forever">
        Florence, this is for you. ❤️
      </div>

    </section>


    <footer>
      Made with love ❤️
    </footer>

  </div>

</body>
</html># stick-around-and-find-out-
Florence, there's something I've wanted to tell you for a long time...
