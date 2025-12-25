# infinity-cube
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Infinity Cube</title>
<meta name="description" content="Play my 3D infinity cube online">
<style>
body {
    margin: 0;
    background: black;
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
}
canvas {
    display: block;
    margin: auto;
    background: black;
    touch-action: none;
}
.ui {
    position: fixed;
    top: 10px;
    left: 10px;
    font-size: 14px;
}
</style>
</head>
<body>

<div class="ui">
    <div>🖱️ Drag / Swipe: Rotate</div>
    <div>⬅️➡️⬆️⬇️: Rotate</div>
    <div>🖱️ Scroll / Pinch: Zoom</div>
    <div>⎵ Space: Pause</div>
</div>

<canvas id="canvas" width="800" height="600"></canvas>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

let width = canvas.width;
let height = canvas.height;

let angleX = 0;
let angleY = 0;
let autoRotate = true;
let zoom = 4;

const vertices = [
    [-1,-1,-1], [-1,-1,1], [-1,1,-1], [-1,1,1],
    [1,-1,-1], [1,-1,1], [1,1,-1], [1,1,1]
];

const edges = [
    [0,1],[1,3],[3,2],[2,0],
    [4,5],[5,7],[7,6],[6,4],
    [0,4],[1,5],[2,6],[3,7]
];

function project(x,y,z){
    const fov=256;
    const scale=fov/(z+zoom);
    return {x:x*scale+width/2, y:-y*scale+height/2};
}

let dragging=false;
let lastX=0;
let lastY=0;

function startDrag(x, y){
    dragging = true;
    lastX = x;
    lastY = y;
}

function moveDrag(x, y){
    if(!dragging) return;
    angleY += (x - lastX) * 0.01;
    angleX += (y - lastY) * 0.01;
    lastX = x;
    lastY = y;
}

function endDrag(){ dragging = false; }

// Mouse events
canvas.addEventListener("mousedown", e=>startDrag(e.clientX, e.clientY));
canvas.addEventListener("mousemove", e=>moveDrag(e.clientX,e.clientY));
canvas.addEventListener("mouseup", endDrag);
canvas.addEventListener("wheel", e=>{
    zoom += e.deltaY*0.01;
    zoom=Math.max(2,Math.min(10,zoom));
});

// Touch events for mobile
canvas.addEventListener("touchstart", e=>startDrag(e.touches[0].clientX, e.touches[0].clientY));
canvas.addEventListener("touchmove", e=>{
    e.preventDefault();
    moveDrag(e.touches[0].clientX, e.touches[0].clientY);
});
canvas.addEventListener("touchend", endDrag);

// Keyboard controls
document.addEventListener("keydown", e=>{
    if(e.code==="Space") autoRotate=!autoRotate;
    if(e.key==="ArrowLeft") angleY-=0.1;
    if(e.key==="ArrowRight") angleY+=0.1;
    if(e.key==="ArrowUp") angleX-=0.1;
    if(e.key==="ArrowDown") angleX+=0.1;
});

function rotate([x,y,z]){
    let y1 = y*Math.cos(angleX) - z*Math.sin(angleX);
    let z1 = y*Math.sin(angleX) + z*Math.cos(angleX);
    let x2 = x*Math.cos(angleY) + z1*Math.sin(angleY);
    let z2 = -x*Math.sin(angleY) + z1*Math.cos(angleY);
    return [x2,y1,z2];
}

function draw(){
    ctx.clearRect(0,0,width,height);
    if(autoRotate) angleY +=0.01;

    const projected = vertices.map(v=>{
        const [x,y,z]=rotate(v);
        return project(x,y,z);
    });

    ctx.strokeStyle="white";
    ctx.lineWidth=2;

    edges.forEach(([a,b])=>{
        ctx.beginPath();
        ctx.moveTo(projected[a].x, projected[a].y);
        ctx.lineTo(projected[b].x, projected[b].y);
        ctx.stroke();
    });

    requestAnimationFrame(draw);
}

draw();
</script>

</body>
</html>
