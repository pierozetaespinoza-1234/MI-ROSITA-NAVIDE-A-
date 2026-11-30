# MI-ROSITA-NAVIDE-A-
 Con mucho cariño para la Rosita hermosa de mi corazón
 <!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Mi calendario para Rosita ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
    background: linear-gradient(135deg, #700b19, #c51d32, #780d1c);
    color: white;
    min-height: 100vh;
    overflow-x: hidden;
}

/* LUCES NAVIDEÑAS */

.luces {
    display: flex;
    justify-content: space-around;
    padding: 15px 5px;
    background: #4c0711;
    position: relative;
    z-index: 2;
}

.luz {
    width: 13px;
    height: 18px;
    border-radius: 50%;
    background: #fff5c2;
    box-shadow: 0 0 15px #fff;
    animation: parpadeo 1.5s infinite alternate;
}

.luz:nth-child(2n) {
    background: #ffcf55;
    animation-delay: .5s;
}

.luz:nth-child(3n) {
    background: #ff8e9d;
    animation-delay: 1s;
}

@keyframes parpadeo {
    from { opacity: .4; transform: scale(.8); }
    to { opacity: 1; transform: scale(1.2); }
}

/* ENCABEZADO */

header {
    text-align: center;
    padding: 45px 15px 25px;
}

header h1 {
    font-size: clamp(2rem, 6vw, 3.5rem);
    color: #fff3d0;
    text-shadow: 0 0 15px #ffd36a;
    animation: aparecer 2s ease;
}

header h2 {
    margin-top: 15px;
    color: #ffe2e5;
    font-size: 1.2rem;
    font-weight: normal;
}

header p {
    margin-top: 18px;
    color: #fff0e8;
    line-height: 1.7;
}

@keyframes aparecer {
    from { opacity: 0; transform: translateY(-25px); }
    to { opacity: 1; transform: translateY(0); }
}

/* CALENDARIO */

.calendario {
    max-width: 950px;
    margin: 25px auto 60px;
    padding: 20px;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 15px;
}

.puerta {
    min-height: 125px;
    border: 2px solid #ffdf91;
    border-radius: 17px;
    background: linear-gradient(145deg, #fff9ed, #f5d8b6);
    color: #a20f28;
    cursor: pointer;
    position: relative;
    overflow: hidden;
    box-shadow: 0 7px 15px #35000a66;
    transition: .35s;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

.puerta:hover:not(:disabled) {
    transform: translateY(-8px) rotate(2deg) scale(1.04);
    box-shadow: 0 0 25px #ffe39b;
}

.puerta .numero {
    font-size: 2.5rem;
    font-weight: bold;
}

.puerta .icono {
    font-size: 1.6rem;
    margin-top: 5px;
}

.puerta:disabled {
    cursor: not-allowed;
    filter: grayscale(.4);
    opacity: .75;
}

.puerta.abierta {
    background: linear-gradient(145deg, #fff0c9, #fff);
    animation: abrir .5s ease;
}

@keyframes abrir {
    0% { transform: scale(.8) rotate(-5deg); }
    60% { transform: scale(1.1) rotate(3deg); }
    100% { transform: scale(1); }
}

/* VENTANA DE SORPRESA */

.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: #250008df;
    z-index: 10;
    justify-content: center;
    align-items: center;
    padding: 20px;
}

.contenido {
    background: linear-gradient(145deg, #fffaf0, #ffe1df);
    color: #870e24;
    border: 4px solid #e8b94f;
    border-radius: 25px;
    padding: 35px 25px;
    max-width: 450px;
    width: 100%;
    text-align: center;
    box-shadow: 0 0 35px #ffdc7b;
    animation: aparecer .5s ease;
}

.contenido h2 {
    font-size: 2rem;
    margin-bottom: 20px;
}

.contenido p {
    font-size: 1.2rem;
    line-height: 1.8;
}

.cerrar {
    margin-top: 25px;
    padding: 12px 28px;
    border: none;
    border-radius: 30px;
    background: #a50d29;
    color: white;
    font-size: 1rem;
    cursor: pointer;
}

.cerrar:hover {
    background: #d12a46;
}

/* NIEVE */

.copo {
    position: fixed;
    top: -20px;
    color: white;
    pointer-events: none;
    z-index: 1;
    animation: caer linear infinite;
}

@keyframes caer {
    to {
        transform: translateY(110vh) rotate(360deg);
    }
}

/* CORAZONES */

.corazon {
    position: fixed;
    bottom: -30px;
    pointer-events: none;
    animation: flotar 7s linear infinite;
    z-index: 1;
}

@keyframes flotar {
    0% { transform: translateY(0) rotate(0); opacity: 0; }
    15% { opacity: .8; }
    100% { transform: translateY(-110vh) rotate(40deg); opacity: 0; }
}

/* PIE */

footer {
    text-align: center;
    padding: 30px 15px;
    color: #ffe8d9;
    line-height: 2;
}

footer .firma {
    color: #ffe39b;
    font-size: 1.3rem;
}

/* RESPONSIVE */

@media(max-width: 600px) {
    .calendario {
        grid-template-columns: repeat(3, 1fr);
        gap: 10px;
        padding: 12px;
    }

    .puerta {
        min-height: 105px;
    }

    .puerta .numero {
        font-size: 2rem;
    }

    header {
        padding-top: 35px;
    }
}

@media(max-width: 350px) {
    .calendario {
        grid-template-columns: repeat(2, 1fr);
    }
}
</style>
</head>

<body>

<div class="luces">
    <span class="luz"></span>
    <span class="luz"></span>
    <span class="luz"></span>
    <span class="luz"></span>
    <span class="luz"></span>
    <span class="luz"></span>
    <span class="luz"></span>
    <span class="luz"></span>
    <span class="luz"></span>
</div>

<header>
    <h1>🎄 Mi Navidad Contigo 🎄</h1>

    <h2>Un calendario especial para mi Rosita ❤️</h2>

    <p>
        24 días, 24 sorpresas y un montón de sentimientos
        que quiero compartir contigo.<br>
        Cada puerta guarda un pequeño pedacito de mi corazón.
    </p>
</header>

<main class="calendario" id="calendario"></main>

<footer>
    <p>Hecho con muchísimo cariño para ti</p>
    <p class="firma">Mi linda Rosita ❤️</p>
    <p>Que cada día de diciembre te recuerde lo especial que eres para mí</p>
    <p>🎁 Feliz Navidad 🎁</p>
</footer>

<div class="modal" id="modal">
    <div class="contenido">
        <h2 id="titulo"></h2>
        <p id="mensaje"></p>
        <button class="cerrar" onclick="cerrarModal()">Cerrar ❤️</button>
    </div>
</div>

<script>

// SORPRESAS DE LOS 24 DÍAS

const sorpresas = [
"Mi Navidad favorita comienza cuando recuerdo que tengo a alguien tan especial como tú en mi vida ❤️",

"Tu sonrisa tiene esa bonita capacidad de convertir un día cualquiera en uno inolvidable",

"Si pudiera guardar un momento para siempre, elegiría uno en el que estuviéramos juntos",

"Me encanta descubrir cada día una nueva razón para quererte",

"Tu mirada tiene una forma muy especial de quedarse en mis pensamientos",

"Gracias por formar parte de mis días y de tantos recuerdos bonitos",

"Hay personas que hacen más bonito el mundo sin siquiera intentarlo, tú eres una de ellas",

"Una fotografía puede guardar un instante, pero mi corazón conserva todo lo que sentimos",

"Me gusta pensar que todavía nos esperan muchísimas experiencias bonitas",

"Tu sonrisa es uno de esos pequeños detalles que nunca me canso de admirar",

"Quiero que nunca olvides lo importante que eres para mí",

"Si diciembre tiene magia, una parte de ella está en poder compartirlo contigo",

"Me enamora tu manera de ser y todos esos pequeños detalles que te hacen única",

"Hoy quiero recordarte que mereces cosas bonitas, momentos felices y muchísimo cariño",

"Cada recuerdo contigo tiene un lugar especial en mi corazón",

"No necesito una Navidad perfecta, me basta con tener motivos para sonreír y uno de ellos eres tú",

"Admiro esa esencia tan tuya que hace que seas alguien tan especial",

"Quiero seguir construyendo recuerdos que algún día podamos mirar con una sonrisa",

"Tu presencia hace que hasta los momentos más sencillos tengan un significado especial",

"Gracias por las risas, las conversaciones y todos esos pequeños momentos",

"Hay sentimientos que las palabras no alcanzan a explicar, y lo que siento por ti es uno de ellos",

"Espero que nunca te falten razones para sonreír, porque tu felicidad también es importante para mí",

"Ya casi llega Navidad, pero uno de mis regalos más bonitos ha sido coincidir contigo",

"Mi querida Rosita, esta última sorpresa es para recordarte que te quiero muchísimo y que deseo que vivamos muchas Navidades llenas de recuerdos bonitos. Feliz Navidad, amor ❤️"
];

// CREAR LAS 24 PUERTAS

const calendario = document.getElementById("calendario");

const fechaActual = new Date();
const esDiciembre2026 =
    fechaActual.getFullYear() === 2026 &&
    fechaActual.getMonth() === 11;

const diaActual = esDiciembre2026 ? fechaActual.getDate() : 0;

const abiertas = JSON.parse(
    localStorage.getItem("puertasRosita") || "[]"
);

for (let i = 1; i <= 24; i++) {

    const puerta = document.createElement("button");

    puerta.className = "puerta";

    const desbloqueada = i <= diaActual;

    if (!desbloqueada) {
        puerta.disabled = true;
    }

    if (abiertas.includes(i)) {
        puerta.classList.add("abierta");
    }

    puerta.innerHTML = `
        <span class="numero">${i}</span>
        <span class="icono">${desbloqueada ? "🎁" : "🔒"}</span>
    `;

    puerta.addEventListener("click", () => {

        if (!desbloqueada) return;

        document.getElementById("titulo").innerText =
            "✨ Día " + i + " ✨";

        document.getElementById("mensaje").innerText =
            sorpresas[i - 1];

        document.getElementById("modal").style.display = "flex";

        puerta.classList.add("abierta");

        if (!abiertas.includes(i)) {
            abiertas.push(i);
            localStorage.setItem(
                "puertasRosita",
                JSON.stringify(abiertas)
            );
        }

        lanzarCorazones();
    });

    calendario.appendChild(puerta);
}

// CERRAR VENTANA

function cerrarModal() {
    document.getElementById("modal").style.display = "none";
}

// NIEVE ANIMADA

function crearNieve() {

    const copo = document.createElement("div");

    copo.className = "copo";
    copo.innerHTML = "❄";

    copo.style.left = Math.random() * 100 + "vw";
    copo.style.fontSize = (10 + Math.random() * 20) + "px";
    copo.style.animationDuration = (5 + Math.random() * 8) + "s";

    document.body.appendChild(copo);

    setTimeout(() => copo.remove(), 14000);
}

setInterval(crearNieve, 250);

// CORAZONES FLOTANTES

function lanzarCorazones() {

    for (let i = 0; i < 12; i++) {

        const corazon = document.createElement("div");

        corazon.className = "corazon";
        corazon.innerHTML = "❤️";

        corazon.style.left = Math.random() * 100 + "vw";
        corazon.style.fontSize = (15 + Math.random() * 25) + "px";
        corazon.style.animationDuration = (3 + Math.random() * 3) + "s";

        document.body.appendChild(corazon);

        setTimeout(() => corazon.remove(), 6500);
    }
}

// CERRAR AL TOCAR FUERA DE LA VENTANA

document.getElementById("modal").addEventListener("click", function(e) {
    if (e.target === this) {
        cerrarModal();
    }
});

</script>

</body>
</html>
