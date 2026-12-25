<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dành tặng Nhiên — Chúc mừng sinh nhật ❤️</title>
<style>
:root{--rose:#d85f8c;--deep:#8f3d60;--cream:#fff9f5;--pink:#ffe0eb}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:radial-gradient(circle at top,#fff8f5,#ffdce8 65%,#f8bfd2);color:var(--deep);font-family:Georgia,serif;text-align:center;overflow-x:hidden}
main{width:min(94%,560px);margin:28px auto;padding:28px 20px 36px;background:#fffaf4eF;border:1px solid #f4c6d4;border-radius:28px;box-shadow:0 16px 45px #9f456322;position:relative;z-index:2}
.kicker{letter-spacing:3px;text-transform:uppercase;font:12px Arial,sans-serif;color:#b76a83}
h1{font-size:clamp(2rem,8vw,3.2rem);margin:12px 0 5px}
h2{font-weight:normal;margin:8px 0}
p{line-height:1.75}
.intro{max-width:390px;margin:15px auto 4px}
.memory-gallery{display:grid;gap:20px;margin-top:28px}
.memory-card{opacity:0;transform:translateY(22px);transition:opacity 1.1s ease,transform 1.1s ease}
.memory-card.show{opacity:1;transform:translateY(0)}
.memory-card img{display:block;width:100%;max-height:300px;object-fit:contain;background:#fff;border-radius:16px;border:5px solid white;box-shadow:0 6px 20px #8d466522}
.memory-message{margin:12px auto 0;text-align:center;color:#a24e70;font-style:italic}
.cake-wrap{height:275px;display:flex;justify-content:center;align-items:flex-end;margin:4px auto 4px;position:relative}
.cake{width:230px;height:220px;position:relative;animation:rise 1.3s ease both}
.plate{position:absolute;bottom:4px;left:0;width:230px;height:20px;border-radius:50%;background:linear-gradient(#fff,#e7b4c4);box-shadow:0 5px 10px #9e536044}
.tier{position:absolute;left:50%;transform:translateX(-50%);border-radius:13px 13px 17px 17px;box-shadow:inset 0 -9px #bd6686}
.tier.bottom{bottom:20px;width:205px;height:65px;background:#e99bb6}
.tier.middle{bottom:80px;width:160px;height:58px;background:#f4b5c9;box-shadow:inset 0 -8px #d982a2}
.tier.top{bottom:134px;width:112px;height:48px;background:#f8d0dc;box-shadow:inset 0 -7px #e6a1b8}
.frost{position:absolute;left:50%;transform:translateX(-50%);height:15px;border-radius:50%;background:#fff8f4;z-index:2}
.f1{bottom:70px;width:205px}.f2{bottom:126px;width:160px}.f3{bottom:174px;width:112px}
.dot{position:absolute;width:9px;height:9px;border-radius:50%;background:#fff5e9;z-index:3}
.d1{bottom:43px;left:48px}.d2{bottom:43px;right:48px}.d3{bottom:100px;left:83px}.d4{bottom:100px;right:83px}
.candle{position:absolute;bottom:180px;left:calc(50% - 6px);width:12px;height:35px;border-radius:4px;background:repeating-linear-gradient(45deg,#fff 0 5px,#dc6f99 5px 9px);z-index:4}
.flame{position:absolute;bottom:211px;left:calc(50% - 7px);width:14px;height:22px;border-radius:50% 50% 45% 45%;background:#ffb52e;box-shadow:0 0 20px 7px #ffc65b88;z-index:5;transform-origin:bottom;animation:flicker .55s infinite alternate}
@keyframes flicker{to{transform:rotate(7deg) scale(1.12)}}
@keyframes rise{from{opacity:0;transform:translateY(35px)}to{opacity:1;transform:translateY(0)}}
button{border:0;border-radius:30px;padding:13px 21px;margin:9px 5px;background:var(--rose);color:white;font-size:15px;cursor:pointer;box-shadow:0 5px 13px #c85b8240}
button:hover{background:#bd4d78}
button:disabled{opacity:.6;cursor:default}
.small{font:12px Arial,sans-serif;color:#a66b80}
#surprise{display:none;margin-top:18px;animation:rise .8s ease}
.envelope{font-size:64px;cursor:pointer;display:inline-block;animation:bob 1.5s infinite}
@keyframes bob{50%{transform:translateY(-8px)}}
#letter{display:none;text-align:left;background:#fff4f5;border:1px solid #efc0d0;border-radius:18px;padding:22px;margin-top:18px;line-height:1.8;animation:rise .8s ease}
#letter h2{text-align:center;color:#b64e78}
.sign{text-align:right;font-size:20px;color:#b64e78}
footer{font:12px Arial,sans-serif;color:#ae7188;margin-top:22px}
.float{position:fixed;bottom:-35px;pointer-events:none;z-index:1;animation:floatUp linear forwards}
@keyframes floatUp{to{transform:translateY(-110vh) rotate(360deg);opacity:0}}
@media(max-width:390px){main{padding:24px 14px}}.photo-grid img{height:150px}.photo-grid img:last-child{height:180px}}

/* Enhanced birthday animations */
.cake{transform-origin:50% 100%;animation:cakeEntrance 1.35s cubic-bezier(.2,.85,.25,1.25) both}
@keyframes cakeEntrance{0%{opacity:0;transform:translateY(75px) scale(.72)}65%{opacity:1;transform:translateY(-9px) scale(1.035)}100%{transform:translateY(0) scale(1)}}
.cake .tier{animation:tierShimmer 3.8s ease-in-out infinite alternate}
@keyframes tierShimmer{from{filter:brightness(1)}to{filter:brightness(1.08)}}
.flame{animation:flameDance .42s ease-in-out infinite alternate;filter:drop-shadow(0 0 7px #ffbd45)}
@keyframes flameDance{0%{transform:rotate(-7deg) scale(.92);opacity:.88}100%{transform:rotate(7deg) scale(1.12);opacity:1}}
.cake.blowing{animation:cakeCelebrate .75s ease}
@keyframes cakeCelebrate{0%,100%{transform:translateY(0) rotate(0)}25%{transform:translateY(-12px) rotate(-2deg)}55%{transform:translateY(-5px) rotate(2deg)}}
#blowBtn{transition:transform .25s,box-shadow .25s}
#blowBtn:active{transform:scale(.94)}
#surprise{transform-origin:top center}
#surprise.pop{animation:surprisePop .9s cubic-bezier(.2,.9,.25,1.3) both}
@keyframes surprisePop{0%{opacity:0;transform:translateY(25px) scale(.75)}70%{opacity:1;transform:translateY(-5px) scale(1.04)}100%{transform:translateY(0) scale(1)}}
.envelope{filter:drop-shadow(0 8px 8px #d87b9b55);transition:transform .3s}
.envelope:hover{transform:translateY(-7px) rotate(-4deg) scale(1.08)}
.envelope.opening{animation:envelopeOpen .85s ease forwards}
@keyframes envelopeOpen{0%{transform:scale(1) rotate(0)}45%{transform:scale(1.25) rotate(8deg)}100%{transform:scale(.2) rotate(-18deg);opacity:0}}
#letter{transform-origin:top center}
#letter.unfold{animation:letterUnfold 1.15s cubic-bezier(.2,.8,.2,1) both}
@keyframes letterUnfold{0%{opacity:0;transform:perspective(800px) rotateX(-35deg) translateY(-18px);clip-path:inset(0 0 100% 0)}100%{opacity:1;transform:perspective(800px) rotateX(0) translateY(0);clip-path:inset(0 0 0 0)}}
.memory-card{opacity:0;transform:translateY(35px) scale(.96);filter:blur(5px);transition:opacity 1.15s ease,transform 1.15s cubic-bezier(.2,.8,.2,1),filter 1.15s ease}
.memory-card.show{opacity:1;transform:translateY(0) scale(1);filter:blur(0)}
.memory-card img{transition:transform .7s ease,box-shadow .7s ease}
.memory-card.show img{animation:photoGlow 2.3s ease .2s both}
@keyframes photoGlow{0%{box-shadow:0 0 0 #e89ab400}50%{box-shadow:0 0 25px #e89ab477}100%{box-shadow:0 6px 20px #8d466522}}
.memory-message{opacity:0;transform:translateY(10px);transition:opacity .8s ease .45s,transform .8s ease .45s}
.memory-card.show .memory-message{opacity:1;transform:translateY(0)}
.float{animation-name:heartDrift;animation-timing-function:ease-in-out}
@keyframes heartDrift{0%{transform:translate3d(0,0,0) rotate(0);opacity:0}10%{opacity:1}50%{transform:translate3d(18px,-55vh,0) rotate(150deg)}100%{transform:translate3d(-12px,-110vh,0) rotate(330deg);opacity:0}}
.sparkle{position:fixed;z-index:5;pointer-events:none;font-size:20px;animation:sparkleBurst 1.25s ease-out forwards}
@keyframes sparkleBurst{0%{opacity:0;transform:translate(0,0) scale(.4)}15%{opacity:1}100%{opacity:0;transform:translate(var(--dx),var(--dy)) scale(1.35) rotate(90deg)}}
@media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;animation-iteration-count:1!important;scroll-behavior:auto!important;transition-duration:.01ms!important}}


/* Polished, responsive finishing touches */
:root{--rose:#cf648b;--deep:#71364f;--cream:#fffaf7;--pink:#ffe4ed;--gold:#d8a85d}
body{background:radial-gradient(ellipse at 12% 8%,#fff 0,#fff7f4 28%,transparent 55%),radial-gradient(ellipse at 90% 18%,#ffe7ef 0,transparent 42%),linear-gradient(145deg,#fff5f0,#fbd5e2 58%,#f5c5d7);background-attachment:fixed}
body:before,body:after{content:"✦";position:fixed;z-index:0;color:#d58ba5;opacity:.32;font-size:26px;pointer-events:none;animation:twinkle 3.8s ease-in-out infinite}
body:before{top:12%;left:5%}body:after{right:7%;top:29%;animation-delay:1.4s}
@keyframes twinkle{0%,100%{opacity:.18;transform:scale(.8) rotate(0)}50%{opacity:.7;transform:scale(1.2) rotate(35deg)}}
main{width:min(94%,590px);margin:clamp(14px,4vh,34px) auto;padding:clamp(22px,5vw,38px) clamp(16px,5vw,30px) 34px;background:rgba(255,252,249,.91);backdrop-filter:blur(12px);border:1px solid rgba(255,255,255,.9);border-radius:30px;box-shadow:0 24px 70px #8f3d6026,0 3px 12px #8f3d6010}
.kicker{display:inline-block;padding:8px 13px;border:1px solid #f0c8d5;border-radius:99px;background:#fff4f7;letter-spacing:2px;font-size:10px}
h1{color:#9c4669;letter-spacing:-1.5px;text-shadow:0 3px 0 #fff}
h2{color:#9a4c6a}
.intro{color:#80586a;font-size:1.02rem;max-width:410px}
.cake-wrap{margin-top:12px}
.cake{filter:drop-shadow(0 12px 12px #9e536422)}
#blowBtn,#musicBtn{border:0;border-radius:999px;background:linear-gradient(135deg,#c95e86,#9f456b);color:white;padding:13px 22px;font:600 14px Arial,sans-serif;letter-spacing:.2px;box-shadow:0 8px 18px #a84d742c;cursor:pointer;transition:transform .2s,box-shadow .2s,filter .2s}
#blowBtn:hover,#musicBtn:hover{transform:translateY(-2px);box-shadow:0 11px 22px #a84d7438;filter:saturate(1.08)}
#blowBtn:focus-visible,#musicBtn:focus-visible,.envelope:focus-visible{outline:3px solid #d8a85d;outline-offset:4px}
#blowBtn:disabled{opacity:.8;cursor:default}
#surprise{padding:20px 12px 8px;margin-top:12px;border-top:1px solid #f3d9e1}
.envelope{width:100px;height:78px;margin:20px auto 10px;display:grid;place-items:center;border-radius:12px;background:linear-gradient(145deg,#f8c4d5,#e99bb6);box-shadow:0 10px 22px #a84d7425;font-size:48px;cursor:pointer;transition:transform .25s,filter .25s}
.envelope:hover{transform:translateY(-5px) rotate(-3deg);filter:saturate(1.1)}
#letter{margin-top:20px;padding:clamp(18px,4vw,28px);background:linear-gradient(145deg,#fffdf9,#fff2f5);border:1px solid #f2d3dc;border-radius:22px;box-shadow:inset 0 0 28px #eab8c51a}
#letter p{color:#725363;text-align:left}
#letter p:first-of-type{color:#a34e70;font-weight:bold;text-align:center}
#letter .sign{text-align:right;color:#9c4669;font-style:italic}
.memory-card{padding:10px 10px 14px;background:#fff;border:1px solid #f3dfe5;border-radius:20px;box-shadow:0 10px 26px #8d466515}
.memory-card img{max-height:360px;object-fit:contain;border:0;border-radius:13px;background:#fff}
.memory-message{padding:0 8px;font-size:.98rem}
footer{margin:24px 0 4px;color:#a16b80;font:12px Arial,sans-serif;letter-spacing:.4px}
#musicBtn{position:fixed;z-index:10;right:14px;bottom:14px;padding:11px 16px;font-size:12px;box-shadow:0 7px 22px #71364f3a}
.small{color:#a27689;font-size:.9rem}
.sparkle{pointer-events:none;z-index:20}
@media(max-width:420px){main{border-radius:23px;margin:10px auto;padding:22px 14px 28px}.cake-wrap{transform:scale(.9);transform-origin:top center;margin-bottom:-20px}#musicBtn{right:10px;bottom:10px;padding:10px 13px}}
@media(prefers-reduced-motion:reduce){body:before,body:after{animation:none}}

</style>
</head>
<body>
<main>
  <div class="kicker">Một món quà nhỏ được làm bằng tất cả yêu thương</div>
  <h1>Chúc mừng sinh nhật!</h1>
  <h2>Nhiên yêu quý của anh ❤️</h2>
  <p class="intro">Anh ước gì hôm nay có thể ở bên cạnh em để cùng đón sinh nhật. Trước khi ngày ấy đến, anh gửi em món quà sinh nhật nhỏ này nhé.</p>

<div class="cake-wrap" aria-label="Chiếc bánh sinh nhật ba tầng với một ngọn nến">
    <div class="cake">
      <div class="plate"></div>
      <div class="tier bottom"></div><div class="tier middle"></div><div class="tier top"></div>
      <div class="frost f1"></div><div class="frost f2"></div><div class="frost f3"></div>
      <div class="dot d1"></div><div class="dot d2"></div><div class="dot d3"></div><div class="dot d4"></div>
      <div class="candle"></div><div class="flame" id="flame"></div>
    </div>
  </div>

  <h2 id="wishTitle">Hãy ước một điều nhé, Nhiên ✨</h2>
  <p class="small">Hãy dành chút thời gian nghĩ về điều ước của em, rồi nhấn vào nút bên dưới nhé.</p>
  <button id="blowBtn" onclick="blowCandles()">Thổi tắt nến nhé 🕯️</button>

  <section id="surprise">
    <h2>Hãy giữ điều ước ấy cho riêng mình nhé 💗</h2>
    <p>Và anh còn một món quà nhỏ nữa dành cho em...</p>
    <div class="envelope" role="button" aria-label="Mở lá thư sinh nhật của em" tabindex="0" onclick="openLetter()" onkeydown="if(event.key==='Enter'||event.key===' ')openLetter()">💌</div>
    <p class="small">Nhấn vào phong bì để đọc lá thư của anh nhé.</p>
  </section>

  <section id="letter">
    <h2>Gửi Nhiên, báu vật nhỏ của anh</h2>
    <p>Chúc mừng sinh nhật em yêu!</p>
    <p>Anh chúc em luôn hạnh phúc, thật nhiều sức khỏe, những ngày tháng bình yên và thành công trong mọi điều em làm. Mong rằng tuổi mới sẽ mang đến cho em thật nhiều lý do để mỉm cười cùng những kỷ niệm đẹp mà em sẽ luôn trân trọng.</p>
    <p>Cảm ơn em vì những cuộc trò chuyện, những tiếng cười, những bộ lọc ngộ nghĩnh và tất cả những khoảnh khắc nhỏ bé mà chúng ta đã cùng chia sẻ. Dù chúng ta cách xa nhau, những điều ấy vẫn có ý nghĩa rất lớn đối với anh.</p>
    <p>Anh hy vọng một ngày nào đó có thể đón sinh nhật cùng em ngoài đời, thay vì chỉ qua màn hình. Cho đến ngày ấy, em hãy biết rằng hôm nay và cả những ngày sau này, anh luôn mong những điều tốt đẹp nhất sẽ đến với em.</p>
    <p>Anh thương em nhiều lắm. ❤️</p>
    <p class="sign">Thương em,<br>Rico</p>
    <div class="memory-gallery" id="memoryGallery">
      <div class="memory-card">
        <img src="data:image/jpeg;base64,UklGRpDZAABXRUJQVlA4WAoAAAAgAAAA5QMA/wUASUNDUBgCAAAAAAIYAAAAAAIQAABtbnRyUkdCIFhZWiAAAAAAAAAAAAAAAABhY3NwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAA9tYAAQAAAADTLQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAlkZXNjAAAA8AAAAHRyWFlaAAABZAAAABRnWFlaAAABeAAAABRiWFlaAAABjAAAABRyVFJDAAABoAAAAChnVFJDAAABoAAAAChiVFJDAAABoAAAACh3dHB0AAAByAAAABRjcHJ0AAAB3AAAADxtbHVjAAAAAAAAAAEAAAAMZW5VUwAAAFgAAAAcAHMAUgBHAEIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFhZWiAAAAAAAABvogAAOPUAAAOQWFlaIAAAAAAAAGKZAAC3hQAAGNpYWVogAAAAAAAAJKAAAA+EAAC2z3BhcmEAAAAAAAQAAAACZmYAAPKnAAANWQAAE9AAAApbAAAAAAAAAABYWVogAAAAAAAA9tYAAQAAAADTLW1sdWMAAAAAAAAAAQAAAAxlblVTAAAAIAAAABwARwBvAG8AZwBsAGUAIABJAG4AYwAuACAAMgAwADEANlZQOCBS1wAAsHoInQEq5gMABj5tMpNGpisqqa1yqlFgDYlnbpK9MgTreG6eSbBzn6MsUeK0uZD0X/DeJP+B4pHrf+p2SegZx69A3z+/0//o9Qz/usG8E6kmE8/Rz87H+9/YR6rv4RvdOe4eQd/5PQd8Z/yv/l/vfNH8l/Qf+H+q/4Hr57E+/nJf/+/9P2F//Hnv+J/8P7veo5++uct67/++oV+K//PHb/+9lfyb//7jYdW//fVEsVnvQTX3m1lATIJr7qHaRbcn8XZ0IRu9hHEzaHaRbcn8XZ4pIVU69traZPQBTswqVJauTqNcxCxJohxpmglRXwJRrmFkJIWJRe2ix0FmRoof7XV9IQf3YK9zb3ZAWJNEOOgsyJzW8BYkxI46MRol1BZkaKNuyNEy/bEjUqRP6fCr5Oo12jJy88nuDpHtsL2hSsahLPrEGeK9GAbX/N6LtBxdTnv8Iv8hVue4AHDL1mefaWABwuJ/5Ac4Jz463ou0HO9foZ16Mi4rxlkXFd6LtBzgnPVWubgA1hASl3CNVh0qZCtjQawd8JfBEVvpbK5ziTW2ul+Wet1ql9yCTrXu0i22vup8/vYDA1J7TtbS+L417Ag+Ut5gGE+mS2/OdsWu9aqOpZRKDlE192191DtxX48F+Ti4jlRdZJPHhn4s/P/HvgNDMnyggEPliyqtvzd119el219NE15BNfdz9PzBgsJKfuZ+D5VIMZb4PlT8aLxjYoxX3UO0i25Sy9xfe9mU0qdBGKTIKDT/IxuHZywfKn4vEqrxOfhIHz2xfGPIVT8axBjGc08nU56mYzNeQVsa8YVd1TiKTIJr7zYOSHqX3fHI2NdnK91BvNVEAOq/y2wwfLFlG/Ew1wFB8qfi6pKshmrGuzlg+VPxeI517qAHQciM/TajDmXbX3OXlhyKoNE9BQkDq4p1ttfdQ5CD5U/F2csHxBv6SaqCkHVD+3skJfuuiNXG0JZB5MgmvuokJfdQ7SkVY/B8pd2mwcjfkvpqi+Lqddkjd9lCZU597dA31iL+3Ruk5r32JfTXZyVzvpFmMKu61VDtIuIL69RAp9Opy7TSAvRNbSbgihzExlZCMEvqZ0xkkyJCfrl5+Kx6mlPxdUpXgR6sOEESc7ex9DVR4aNHhDhJNmxk49jYEA+HJXtnIzzmG/XVN503E8E+8/fVX0sp2TUSjdMXea5WizXACCAe4/iCNuEe88/qAdLtrdz/4qGAzwS4wbwHEOrTIDeMyxiv2cW8Kou4R7zgDXyJeJphni7TOK3x6X+3/EfZCLuYHtAUhLUQSmm/Qe/GpdLtwy53v95yEcG3QPwDspIx2D+g/uI+bNzFCkIMOhpLN+9j0pEfdsGUeCciyKj/DwubwHu0x9lq4j45ft03UEOunn7eD4+fGY/WREw4uU3H+JSFPINTpjnJJQppNcft4vuptgf405KSl7X+2XRg6ro5nCOCTO+UmGpdfaVUiRjuSMdzIkXWBqNjw2kewrAJGbxchhOoSxW6uXUJgw06j2NGauf/P3i9ueHZLqlIOr54Ps1NSgin5YJo3f842d45hiQh+FUz70vvbv28EBd+5vkSoBk5QL5w4LdoVxpfV29jVNrioQHhIQL5fPa7jCsPD0M4YT5sLMk4BqLIP/Oy6t+ctTlEjygK2CSe5WXCJY41W9ct350VDns/3jpq6Fu0uQKN4PNAP5NaeODEHckXDli/5CUKwmI6jiBCmCxVRc7oCbZ/8+wlSnKWD4A7OTWsFj0nXzld9VyLkIG4oLZhef8V3TqxrHy0lfVlR/8x9SRUweWxYG2Usmc73RpZb6ecM5YvSmPYQiO4c455LHoCcFq2PlIJ0dtuDj0+PFfV/VQcPXfqTihVu0ZrlOuPfhUr2h+fTcDWY4RDWdpYF+VeGANpbYiJdG5KxSU6U075mYT8j9eT9og2ZBIROvzuwOQA05aJtvh747lUPQgkdFojIhD+gmxGRes04bDvhkwyeZ6L6EnysfPqLvx4LapulNZx0dnvwUuSh24QCeExDA3sUw5UUb5g59S8crP1rnhyspLqLTHI5Of3Tbt6yzknF40TeHdqgyI1NP+bF67fOdhLAk3i8ZaSQ/JsgHHf7mlV6azC/O7BPdNT/vjU7g40//a1aPsA9eYc52+vihuwIluSUT6T/pU3jn42Z6cjy1trCgwvA0yiWxo84jmB/hp08RU5iV6gxDZaZvnoVWPwPNJIQTrAnCDVFFD5BTpDIj195Y5VNo1r9f3HaNm3/m9qiw0jPnMv1l2ZFAy+VAl+5WyedGbXiV1cWS0zWtHqdytCJivXnbsZeCExSLNDhH3U9Qs5TK6SGipeeRZaY+Cie+y7/KVdCL9TcjdKdyx39ozkyePw5FT5VQlg7TKezVJQQposCfIJI/sI3zST0vb8BavV/9Y0wb0tSoQ6G229LDAXXcEyOw6yYU5keqegE6BjnkV+54KIgCw0hYQUDsPtQceUart8Hdjtm+Kd30znk4c7kA+N7/X/Lv2+E/XharDnuV2Xmx9/5tCU5AI8txdQDKGZBxp0l4hYcWmYeIee5pYzTyVURuIGKAiBgnmcd4kszo7oPsBN6zyHJjLhMukasj0akNEIe18EafifdfHTOlwE5i1op5oz2vZNZY8WtP97NEA8f3i94tIu5Iq2bRsg1l91Bs/pAgmZcHtvYlqhT9Ua5Nbea9ZPd0cxMyiSHqXRFrySrVoqqJp6PN479XygtoXuVvs9M1CFraNO5yxUtJQbT1ONz/Kq7jecElzLrWZLBelL0UKinNlwXNMT6LJBw+irmYHmwWloauGkARnfS0oZvJUokIu+viv2vwXywOP6GmKaaIr9Gn4cAIQ+tz+zkMqAniZg818CSK42Y7bafgLLcJgc1R/bxsmqSP8POaQdqNOdbm+pZImnVw/RzO1iPF6s8kQZ30WVJ9+UmGzcooFM2FFnZICmMOmpGptE5UdXwk7xFRl+uj9xqhuMauWU8w97Abd7whooSnQfbEqKWlqe9f/dYMQ03xh+mC9F8RQEbwEh4y3nVNPV62qKbbGIQ67gsIgWX2+QA0+r3JV980tXCHuqDbBY6Eyuy0ss5jrjbYvbnsDRVx5qzkSGVyuf/7ypAgpvUvhEESX/ViMlQO/vTlaQ2PJnqVWx0lGA8t5hSARLzryAoWeBVM3YYqPFQletJPfeagN3HTBGrVdOfHJeLtWJmCF8iLszyThZ1Id27/O61XlT9mDcT8UqdgQnOYywOXkec4lmbE9ToIjFdgJZTPYlDnM8MNIUMrUtN6fEfa3FojPWuyacTSXzT1S9sR2vzr2dd7CnQkNMgcHdH9Jna57h2DO3ih5K8lmTPQKhleuHe33zAjIPcmEAxT4Gt5HqroCq3NziMd8E3QvQBxAYszZVZaW+131qADfl6hO025CsD46qMwn8IEVhJXUphRH8nU1tyGAIG+a1WgFxZvXIDpyqU4Hqw16Qz32TUDWZ7Q4MxGN9HPwsU9R90hT5i24N8dT61bMjypQ0XG78xyPN96THT1HIkNKmiNKS2Rbd8/Gm5m0o4OPhI1wTkEUBU6SqqT6CWEujGaAaTh9RVHIDdtuEnTGwltqzEaOCq0eTUbP5k6iLftat8xQb3nO8DzMjRGs6fucvxLXh57oOtahItFYcxNb7M5nCs9GwyclSIz7i99Q7r3FgZT49063BCvSYOtKMdbrqeXc9+DHsQDqX19LEcNqo43wyFyP62SjXQN+MU7o9twA7jd+PTYsQVNZiV597nJ+sEcUH+F2GvzoL23kL9wYj3kvwJULldaF9eLUV6ucGKs0XAUvkPjoKTMvTWHCebaB9V6ba2iyZRJdkTmYCrzmd0x5XUZD8COG7YWt4LFCXtEl4hugfLnVNi+ZRdHzAw18M5A6pfWIaNka6/KtJH+il/aE2f5lSi5wLPAu0PAxJqlde3svVhiU4KTkxVPPjiU6+PyyGIPRyYpDag/RtgRwuGEQgWe6gGMwY48oPLPmKpFm/emXadjYiS3DBJz6nKk18LefugxSLxsnjnyKoSQBK7f20U/39Wt36Kf+ctxmiCEkXtRcocIF1A8lZU23SpPOGYboSCoVG8NzjvKsNMTFkeKYMC4iWC5c4V9nbBKy93GNQUWtDRlAFgi9Ve5AhaV1wEOJLU1N3vFnmEzIpUeYkBy/nDmkZmJrHD1CqvyqMuULF/lCu2A6IqNBBQkj7JPayd7MGTtYnDECx02bgr6KTikgzwE/fpr76Lz17QavgnyUnb9OSPS2/MB1GPwSUL4Fgvmr1mrlHU4ULCx8rUmAbxuctQMapRaw1uK8Cd83VBbjFl60jDExKRAtPW+NWOLRlKJ4ZTiieJ9w8HjcouHo9lvWGNQOP75zbwHX/wsuVyYW1kKPI+iisTnT80tZKj+RYjGcTEJgrnwNLKmvpvIAJttVh2UDUYBN5dtkMPH4nm+JeEXZUw1CuV4LNJYrxmQrA397CFuXs3rUpW+ZcgDjzqChQuTELVCCu7wu+w59HJtbJvyZmpCLtALCyQhz0iyat5bTuS5IX3DOMvmZzLLxQa7O+9m8R8syw6qNMDlmcL2WBdcyzLYIm4LICa/5ZsOzBo0I7eDSRJ1n6yjk728nXYOLtbf4KyC8+w6/H5DecNchtcC/U5xbzFxvrtNAkrXChCh7hsygQ6BmObPnucIh8U1Ug+Qr0GjRq/UGRupZ1YROXh9PMdRRha4rCRpr8Z9aRIVSig+QMh0vrQo/iyGLvoIBWI0KXe0eo3UVqq7QckOs+/vnR4mn6WLo2TTsKLGT0+hh9smlzXhve/QWCaxuVnTvxZ1dfJBGkADKz5AiJusbb/cA6wpkaL7L79PsKCqsq99uWhigHZ1W4iggVgq+5hN2+7KMgjIQ+iHNtc1Cv9hE5i4cvD3XXHv5RRDArfJ9kHxUsI99GidHbkceZkLXQhxaljZKn8jPUtYd8dOhwxffpCLeylpHa6TEc8bPZYxsZrPZZ5PjfOtlyzbK3CE/qKVVfK8bU7jkjuZpk5rFbqyisztiZWaBNSUPxnfieMSZf6Dnntbkjm+j0Rc9s4u7BZSuypF9Mn+JvNgFEZ7hmWqJzM/AiYdYFV/92afr0Qcki4bjQdt9IJg2aEEMfBkzzVx/+V4fSk0LpNafoXMeBhP3lKpQWTq8O8fVSIAW2IC3+0r9qaCA9L/c4fOb6RSacaAdw8MnRQkLl7w1gTZLlcGRi7JqNwOt+W+n5sgvAyTJ4Bev6TAAoawj+FnSl3Hi4NEMNc7QaRF8eU501fF7DuQGrxGxmTHwk+XC7kz6g+RSuqkxDBSkWYqekEBqbdnwYPa8ogjsOHWRuwdbjtfIYHggJGPfHywTaLXS9jzLQdrhKPn0CcrmVaJsgJFu4AC+7VLzcpUvDnRjOBabGX1zQqY9jJZ5xSVPJGzC+2zXbW+kpCPpNkjmmohELaj36+6tUt+cMWBAwZ3C9Giy0V1Dg2d7svco79aRMJb6mOmBZBbtvydWqXplNCkT9d4x# for-nhien