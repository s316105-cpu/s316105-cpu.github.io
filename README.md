<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<title>猜歌遊戲</title>
<style>
body { font-family: Arial, sans-serif; text-align: center; margin-top: 50px; }
#player { margin: 20px auto; }
button { padding: 10px 20px; font-size: 16px; cursor: pointer; margin: 5px; }
</style>
</head>
<body>

<h1>猜歌遊戲</h1>
<p>點「播放片段」播放 10 秒，你能猜出歌名嗎？</p>

<div id="player"></div>
<button id="playBtn">播放片段</button>
<p id="songHint"></p>

<script src="https://www.youtube.com/iframe_api"></script>
<script>
let player;
let songs = [
  {id: "dQw4w9WgXcQ", name: "示範歌曲 1"}, 
  {id: "3JZ4pnNtyxQ", name: "示範歌曲 2"}, 
  {id: "kJQP7kiw5Fk", name: "示範歌曲 3"}
];

function onYouTubeIframeAPIReady(){
  player = new YT.Player('player', { height: '200', width: '320', videoId: songs[0].id, playerVars: { controls: 1, rel: 0, modestbranding: 1 } });
}

document.getElementById('playBtn').addEventListener('click', ()=>{
  let currentSong = songs[Math.floor(Math.random()*songs.length)];
  player.loadVideoById({videoId: currentSong.id, startSeconds: 30});
  player.playVideo();
  setTimeout(()=> player.pauseVideo(), 10000);
  document.getElementById('songHint').textContent = "猜猜這首歌是什麼？";
});
</script>

</body>
</html>
