//won't properly work on open-processer but will work on p5js not sure about other js websites. if the "puzzle" is to hard just press 5 for the details of the "art"
class Particle {
    // setting the co-ordinates, radius and the
    // speed of a particle in both the co-ordinates axes.
    constructor() {
        this.x = random(0, width);
        this.y = random(0, height);
        this.r = random(1, 8);
        this.xSpeed = random(-1, 1);
        this.ySpeed = random(-1, 1);
    }

    // creation of a particle.
    createParticle() {
        noStroke();
        fill('#811CB9');
        circle(this.x, this.y, this.r);
    }

    // setting the particle in motion.
    moveParticle() {
        if (this.x < 0 || this.x > width)
            this.xSpeed *= -1;
        if (this.y < 0 || this.y > height)
            this.ySpeed *= -1;
        this.x += this.xSpeed;
        this.y += this.ySpeed;
    } // this function creates the connections(lines)
    // between particles which are less than a certain distance apart
    joinParticles(particles) {
        particles.forEach(element => {
            let dis = dist(this.x, this.y, element.x, element.y);
            if (dis < 85) {
                stroke('rgba(255,255,255,0.04)');
                line(this.x, this.y, element.x, element.y);
            }
        });
    }
}

// an array to add multiple particles
let particles = [];

function setup() {
    a = 1
    createCanvas(1000, 600);
    for (let i = 0; i < width / 10; i++) {
        particles.push(new Particle());
    }

}

function draw() {
    clear()
    stroke(10)
    fill(1000, 1000, 1000)
    background(40, 0, 40);
    click()
    puzzle()
    frameRate(999)
    for (let i = 0; i < width; i++) {
        let r = random(255);
        stroke(r);
        line(i, 0, i, height);
    }
    //ground
    fill(125, 0, 125)
    rect(-5, 550, 2000, 200)
    //human
    fill(10)
    circle(525, 500, 35)
    rect(518, 515, 20, 70)
    //something sourrounding the eye
    fill(45, 0, 45)
    ellipse(500, 0, 1200, 500)
    //eye parts
    fill(130, 0, 130)
    ellipse(500, 130, 170, 180)
    fill(90, 0, 90)
    displayeye(500, 130, 150); //eye
    fill(1000)
    displayeye(490, 135, 70)
    for (let i = 0; i < particles.length; i++) {
        particles[i].createParticle();
        particles[i].moveParticle();
        particles[i].joinParticles(particles.slice(i));
    }
}

function displayeye(x, y, d) {
    //circle(x,y,d)
    let angle = atan2(mouseY - y, mouseX - x);
    let pd = 0.35 * d;
    let pr = 0.35 * d;

    let x2 = x + pd * cos(angle);
    let y2 = y + pd * sin(angle);

    circle(x2, y2, pr);

}

function click() {
    if (mouseIsPressed) {
        fill(1000)
        textSize(35)
        text("🕈︎♒︎♋︎⧫︎ ♒︎♋︎❖︎♏︎ ⧫︎♒︎♏︎⍓︎ ♎︎□︎■︎♏︎ ⧫︎□︎ ❍︎♏︎✍︎   k", 60, 400) //"What have they done to me?"
    } else {
        textSize(50)
        text("Everything is        fine", 250, 400)
        textSize(0)
    }
}

function puzzle() {
    if (keyIsPressed)
        if (key === "k") {
            fill(1000, 0, 0)
            textSize(50)
            text("NOT", 540, 400)
        }

    if (key === "n") {
        clear()
        fill(0)
        textSize(24)
        text("Experiment log #26: test subject #5 has successlly transformed, however its form is a fail", 5, 320)
    }

    if (key === "o") {
        clear()
        fill(0)
        textSize(22.4)
        text("Experiment log #27: #5 has become a gaint eye, its able to communicate and does not need nutrients.", 5, 380)
    }

    if (key === "t") {
        clear()
        fill(0)
        textSize(22.4)
        text("Experiment log #28:all attempts to kill #5 has failed, those who attacked it  all died we shou-👎✋☜5 ", 5, 420)
    }
    if (key === "5") {
        clear()
        console.log("Details on the art, subject 5 was at human intill a unkown group turned him into what we see right now, the dark figure was his human body, the background is to show how messed got after the experiment.")
    }

}