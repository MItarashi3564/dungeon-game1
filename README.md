[index.html](https://github.com/user-attachments/files/26370246/index.html)
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ダンジョンゲーム</title>
<style>
  body { background:#111; color:#fff; text-align:center; font-family:sans-serif; }
  canvas { background:#000; margin-top:10px; }
  button { margin:5px; padding:10px 15px; font-size:16px; }
  .controls { margin-top:10px; }
</style>
</head>
<body>
<h1>ダンジョン探索ゲーム（タイムアタック）</h1>

<p id="mode"></p>
<p id="info"></p>
<p id="timer"></p>
<p id="best"></p>

<div>
  <button onclick="selectMode(25)">25ステージ</button>
  <button onclick="selectMode(50)">50ステージ</button>
  <button onclick="selectMode(100)">100ステージ</button>
</div>

<button onclick="startGame()">最初からやり直す</button>

<canvas id="game" width="320" height="320"></canvas>

<div class="controls">
  <div><button onclick="move(0,-1)">↑</button></div>
  <div>
    <button onclick="move(-1,0)">←</button>
    <button onclick="move(1,0)">→</button>
  </div>
  <div><button onclick="move(0,1)">↓</button></div>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");
const tileSize = 32;

let stage = 1;
let difficulty = 1;
let map;
let player;

let maxStage = 100; // ←ここが部門

let startTime = Date.now();
let timerInterval;

let bestTimes = JSON.parse(localStorage.getItem("bestTimes") || "{}");

function updateBestDisplay(){
  const key = `best_${maxStage}`;
  const time = bestTimes[key];
  document.getElementById("best").textContent = time ? `ベスト(${maxStage}): ${time}秒` : `ベスト(${maxStage}): なし`;
}

function selectMode(num){
  maxStage = num;
  document.getElementById("mode").textContent = `モード: ${num}ステージ`;
  updateBestDisplay();
  startGame();
}

const stages = [
  { difficulty:1, map:[
    [1,1,1,1,1,1,1,1,1,1],
    [1,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,1,1,1,1,0,1],
    [1,0,1,0,0,0,0,1,0,1],
    [1,0,1,0,1,1,0,1,0,1],
    [1,0,0,0,1,0,0,0,0,1],
    [1,1,1,0,1,0,1,1,1,1],
    [1,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,1,1,1,1,2,1],
    [1,1,1,1,1,1,1,1,1,1]
  ]},
  { difficulty:2, map:[
    [1,1,1,1,1,1,1,1,1,1],
    [1,0,0,1,0,0,0,1,0,1],
    [1,1,0,1,0,1,0,1,0,1],
    [1,0,0,0,0,1,0,0,0,1],
    [1,0,1,1,1,1,1,1,0,1],
    [1,0,0,0,0,0,0,1,0,1],
    [1,1,1,1,1,1,0,1,0,1],
    [1,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,1,1,1,1,2,1],
    [1,1,1,1,1,1,1,1,1,1]
  ]},
  { difficulty:3, map:[
    [1,1,1,1,1,1,1,1,1,1],
    [1,0,1,0,0,0,1,0,0,1],
    [1,0,1,0,1,0,1,0,1,1],
    [1,0,0,0,1,0,0,0,0,1],
    [1,1,1,0,1,1,1,1,0,1],
    [1,0,0,0,0,0,0,1,0,1],
    [1,0,1,1,1,1,0,1,0,1],
    [1,0,0,0,0,1,0,0,0,1],
    [1,0,1,1,1,1,0,1,2,1],
    [1,1,1,1,1,1,1,1,1,1]
  ]}
];

function findPath(grid){
  const queue = [[1,1]];
  const visited = Array.from({length:10},()=>Array(10).fill(false));
  const parent = {};
  visited[1][1] = true;

  while(queue.length){
    const [x,y] = queue.shift();
    if(grid[y][x] === 2){
      let path = [];
      let key = `${x},${y}`;
      while(key){
        const [px,py] = key.split(',').map(Number);
        path.push([px,py]);
        key = parent[key];
      }
      return path;
    }

    const dirs = [[1,0],[-1,0],[0,1],[0,-1]];
    for(const [dx,dy] of dirs){
      const nx = x+dx;
      const ny = y+dy;
      if(!visited[ny][nx] && grid[ny][nx] !== 1){
        visited[ny][nx] = true;
        parent[`${nx},${ny}`] = `${x},${y}`;
        queue.push([nx,ny]);
      }
    }
  }
  return [];
}

function startStage(){
  const data = stages[Math.floor(Math.random()*stages.length)];
  map = JSON.parse(JSON.stringify(data.map));
  player = {x:1,y:1};
  difficulty = data.difficulty;

  const path = findPath(map);
  const pathSet = new Set(path.map(p => p.join(',')));

  let placed = 0;
  while(placed < difficulty){
    let tx = Math.floor(Math.random()*8)+1;
    let ty = Math.floor(Math.random()*8)+1;
    const key = `${tx},${ty}`;
    if(map[ty][tx] === 0 && !pathSet.has(key)){
      map[ty][tx] = 3;
      placed++;
    }
  }

  document.getElementById("info").textContent = `ステージ ${stage} / 難易度 ★${difficulty}`;
  draw();
}

function updateTimer(){
  const sec = ((Date.now() - startTime)/1000).toFixed(2);
  document.getElementById("timer").textContent = `タイム: ${sec}秒`;
}

function draw(){
  ctx.clearRect(0,0,320,320);
  for(let y=0;y<10;y++){
    for(let x=0;x<10;x++){
      if(map[y][x]===1) ctx.fillStyle="gray";
      else if(map[y][x]===2) ctx.fillStyle="gold";
      else if(map[y][x]===3) ctx.fillStyle="purple";
      else continue;
      ctx.fillRect(x*tileSize,y*tileSize,tileSize,tileSize);
    }
  }
  ctx.fillStyle="red";
  ctx.fillRect(player.x*tileSize,player.y*tileSize,tileSize,tileSize);
}

function move(dx,dy){
  let nx = player.x + dx;
  let ny = player.y + dy;
  if(map[ny][nx] !== 1){ player.x = nx; player.y = ny; }

  if(map[ny][nx] === 2){
    if(stage >= maxStage){
      clearInterval(timerInterval);
      const finalTime = ((Date.now()-startTime)/1000).toFixed(2);
      const key = `best_${maxStage}`;

      if(!bestTimes[key] || finalTime < bestTimes[key]){
        bestTimes[key] = finalTime;
        localStorage.setItem("bestTimes", JSON.stringify(bestTimes));
        alert(`クリア！\nタイム: ${finalTime}秒\n✨ベスト更新！`);
      } else {
        alert(`クリア！\nタイム: ${finalTime}秒`);
      }

      updateBestDisplay();
      return;
    }
    stage++;
    startStage();
    return;
  }

  if(map[ny][nx] === 3){
    alert("トラップ！スタートへ");
    player = {x:1,y:1};
  }

  draw();
}

// PC操作
document.addEventListener("keydown", e=>{
  if(e.key==="ArrowUp") move(0,-1);
  if(e.key==="ArrowDown") move(0,1);
  if(e.key==="ArrowLeft") move(-1,0);
  if(e.key==="ArrowRight") move(1,0);
});

function startGame(){
  stage = 1;
  startTime = Date.now();
  clearInterval(timerInterval);
  timerInterval = setInterval(updateTimer, 100);
  startStage();
}

// 初期モード
selectMode(100);
</script>
</body>
</html>
