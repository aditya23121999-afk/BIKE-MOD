# BIKE-MOD

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BIKEFORGE | Custom Motorcycle Studio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #090b0e;
    color: white;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: #101419;
    border-bottom: 1px solid #292f36;
}

.logo {
    font-size: 27px;
    font-weight: 900;
    letter-spacing: 3px;
}

.logo span {
    color: #ff5722;
}

nav a {
    color: #ddd;
    text-decoration: none;
    margin-left: 25px;
    font-size: 14px;
}

nav a:hover {
    color: #ff5722;
}

.hero {
    min-height: 490px;
    padding: 100px 8%;
    background:
    linear-gradient(90deg, #090b0e 20%, rgba(9,11,14,.5)),
    url("https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=1800")
    center/cover;
    display: flex;
    align-items: center;
}

.hero-content {
    max-width: 620px;
}

.tag {
    color: #ff5722;
    letter-spacing: 4px;
    font-size: 12px;
    font-weight: bold;
}

.hero h1 {
    font-size: clamp(42px, 7vw, 76px);
    margin: 18px 0;
    line-height: 1;
}

.hero h1 span {
    color: #ff5722;
}

.hero p {
    color: #c0c4ca;
    line-height: 1.8;
}

.btn {
    display: inline-block;
    margin-top: 25px;
    background: #ff5722;
    color: white;
    padding: 15px 27px;
    border: none;
    cursor: pointer;
    font-weight: bold;
    text-decoration: none;
    border-radius: 4px;
}

.btn:hover {
    background: #df4012;
}

section {
    padding: 65px 8%;
}

.section-title {
    font-size: 32px;
    margin-bottom: 12px;
}

.subtitle {
    color: #929ba5;
    margin-bottom: 35px;
    line-height: 1.6;
}

.bike-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 20px;
}

.bike-card {
    background: #151a20;
    border: 1px solid #29313a;
    border-radius: 8px;
    overflow: hidden;
    transition: .3s;
}

.bike-card:hover {
    transform: translateY(-6px);
    border-color: #ff5722;
}

.bike-card img {
    width: 100%;
    height: 175px;
    object-fit: cover;
}

.bike-card div {
    padding: 18px;
}

.bike-card h3 {
    margin-bottom: 10px;
}

.price {
    color: #ff7043;
    font-weight: bold;
}

.select-bike {
    width: 100%;
    padding: 12px;
    margin-top: 15px;
    background: #ff5722;
    color: white;
    border: none;
    cursor: pointer;
    border-radius: 4px;
    font-weight: bold;
}

.builder {
    background: #101419;
}

.builder-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
}

.panel {
    background: #171d24;
    border: 1px solid #303944;
    padding: 25px;
    border-radius: 8px;
}

.panel h3 {
    margin-bottom: 20px;
    color: #ff7043;
}

label {
    display: block;
    margin: 17px 0 8px;
    color: #c9ced4;
    font-size: 14px;
}

select, input {
    width: 100%;
    padding: 13px;
    background: #0b1015;
    color: white;
    border: 1px solid #3b4652;
    border-radius: 4px;
}

.option {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 13px 0;
    border-bottom: 1px solid #303944;
    gap: 12px;
}

.option label {
    margin: 0;
}

.option input {
    width: 19px;
    height: 19px;
    accent-color: #ff5722;
}

.summary {
    margin-top: 22px;
    background: #0d1217;
    padding: 20px;
    border-radius: 6px;
}

.summary-row {
    display: flex;
    justify-content: space-between;
    margin: 15px 0;
    color: #c5ccd3;
    gap: 12px;
}

.total {
    border-top: 1px solid #46515c;
    padding-top: 18px;
    color: white;
    font-size: 23px;
    font-weight: bold;
}

.budget-status {
    margin-top: 12px;
    font-size: 13px;
    color: #ff7043;
}

.build-list {
    color: #c9ced4;
    padding-left: 20px;
    line-height: 2;
    margin-top: 15px;
}

.about-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}

.about-card {
    background: #151a20;
    padding: 25px;
    border-radius: 8px;
    border-bottom: 3px solid #ff5722;
}

.about-card h3 {
    margin-bottom: 12px;
}

.about-card p {
    color: #9ca6b0;
    line-height: 1.7;
}

footer {
    text-align: center;
    padding: 35px 8%;
    background: #101419;
    color: #858e99;
    line-height: 2;
}

footer span {
    color: #ff5722;
}

@media(max-width: 750px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        margin: 0 7px;
        font-size: 12px;
    }

    .builder-grid {
        grid-template-columns: 1fr;
    }

    .hero {
        padding: 75px 7%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">BIKE<span>FORGE</span></div>

    <nav>
        <a href="#home">HOME</a>
        <a href="#bikes">BIKES</a>
        <a href="#builder">CUSTOMIZE</a>
        <a href="#about">ABOUT</a>
    </nav>
</header>

<div class="hero" id="home">
    <div class="hero-content">
        <div class="tag">THE ART OF MOTORCYCLE BUILDING</div>

        <h1>BUILD YOUR<br><span>OWN MACHINE.</span></h1>

        <p>
            Your motorcycle. Your imagination.
            Create a unique custom build with premium
            modifications, aggressive styling and
            personalized details.
        </p>

        <a href="#builder" class="btn">START BUILDING →</a>
    </div>
</div>

<section id="bikes">
    <h2 class="section-title">CHOOSE YOUR MACHINE</h2>

    <p class="subtitle">
        Select your motorcycle and start creating your dream build.
        Prices below are illustrative base prices.
    </p>

    <div class="bike-grid">

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=600" alt="Adventure motorcycle">
            <div>
                <h3>Adventure Beast</h3>
                <p class="price">₹3,50,000</p>
                <button class="select-bike" onclick="chooseBike('Adventure Beast')">SELECT BIKE</button>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1558981403-c5f9899a28bc?w=600" alt="Cafe racer motorcycle">
            <div>
                <h3>Street Racer</h3>
                <p class="price">₹2,80,000</p>
                <button class="select-bike" onclick="chooseBike('Street Racer')">SELECT BIKE</button>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=600" alt="Cruiser motorcycle">
            <div>
                <h3>Dark Cruiser</h3>
                <p class="price">₹3,20,000</p>
                <button class="select-bike" onclick="chooseBike('Dark Cruiser')">SELECT BIKE</button>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?w=600" alt="Sport motorcycle">
            <div>
                <h3>Street Fighter</h3>
                <p class="price">₹2,50,000</p>
                <button class="select-bike" onclick="chooseBike('Street Fighter')">SELECT BIKE</button>
            </div>
        </div>

    </div>
</section>

<section class="builder" id="builder">

    <h2 class="section-title">CUSTOM BUILD STUDIO</h2>

    <p class="subtitle">
        Choose your modifications and calculate your estimated build cost.
    </p>

    <div class="builder-grid">

        <div class="panel">
            <h3>01 / YOUR CONFIGURATION</h3>

            <label>Motorcycle</label>
            <select id="bike" onchange="calculate()">
                <option value="Adventure Beast">Adventure Beast</option>
                <option value="Street Racer">Street Racer</option>
                <option value="Dark Cruiser">Dark Cruiser</option>
                <option value="Street Fighter">Street Fighter</option>
            </select>

            <label>Paint / Colour Theme</label>
            <select id="paint" onchange="calculate()">
                <option value="Factory Black">Factory Black - ₹5,000</option>
                <option value="Matte Black">Matte Black - ₹12,000</option>
                <option value="Military Green">Military Green - ₹15,000</option>
                <option value="Custom Graphics">Custom Graphics - ₹20,000</option>
            </select>

            <h3 style="margin-top:30px">02 / MODIFICATIONS</h3>

            <div id="mods"></div>

            <label>Your Budget (₹)</label>
            <input type="number" id="budget" value="500000" min="0" oninput="calculate()">

            <button class="btn" onclick="resetBuild()">RESET BUILD</button>
            <button class="btn" onclick="saveBuild()">SAVE BUILD</button>
        </div>

        <div class="panel">
            <h3>03 / BUILD SUMMARY</h3>

            <p style="color:#9ca6b0">
                Your customized motorcycle project.
            </p>

            <div class="summary">

                <div class="summary-row">
                    <span>Selected Bike</span>
                    <strong id="bikeName">Adventure Beast</strong>
                </div>

                <div class="summary-row">
                    <span>Base Price</span>
                    <strong id="base">₹3,50,000</strong>
                </div>

                <div class="summary-row">
                    <span>Paint Cost</span>
                    <strong id="paintCost">₹5,000</strong>
                </div>

                <div class="summary-row">
                    <span>Modifications</span>
                    <strong id="modCost">₹0</strong>
                </div>

                <div class="summary-row total">
                    <span>BUILD TOTAL</span>
                    <span id="total">₹3,55,000</span>
                </div>

                <div class="budget-status" id="budgetStatus"></div>
            </div>

            <h3 style="margin-top:25px">YOUR SELECTED MODS</h3>

            <ul class="build-list" id="buildList">
                <li>No modifications selected.</li>
            </ul>

            <p style="color:#929ba5; font-size:12px; margin-top:25px; line-height:1.7">
                * All prices are illustrative estimates, not dealer quotations.
                Verify compatibility, insurance implications and local road
                legality before purchasing or installing modifications.
            </p>

        </div>

    </div>
</section>

<section id="about">
    <h2 class="section-title">WHY BIKEFORGE?</h2>

    <p class="subtitle">
        We believe every motorcycle should reflect its rider.
    </p>

    <div class="about-grid">

        <div class="about-card">
            <h3>01. PERSONALIZATION</h3>
            <p>Choose the style, paint and accessories that match your personality.</p>
        </div>

        <div class="about-card">
            <h3>02. BUDGET CONTROL</h3>
            <p>Calculate your estimated modification costs before starting your build.</p>
        </div>

        <div class="about-card">
            <h3>03. UNIQUE BUILDS</h3>
            <p>Explore different motorcycle styles and create your own combination.</p>
        </div>

    </div>
</section>

<footer>
    <div class="logo">BIKE<span>FORGE</span></div>
    <p>BUILD YOUR MACHINE. DEFINE YOUR ATTITUDE.</p>
    <p>© 2026 BIKEFORGE | Student Web Technology Project</p>
</footer>

<script>

const bikePrices = {
    "Adventure Beast": 350000,
    "Street Racer": 280000,
    "Dark Cruiser": 320000,
    "Street Fighter": 250000
};

const paintPrices = {
    "Factory Black": 5000,
    "Matte Black": 12000,
    "Military Green": 15000,
    "Custom Graphics": 20000
};

const modifications = [
    {name:"Premium LED Headlight", price:4500},
    {name:"Alloy Wheels", price:18000},
    {name:"Crash Guards", price:6500},
    {name:"Touring Seat", price:5500},
    {name:"Handlebar Upgrade", price:3500},
    {name:"Touring Windshield", price:4500},
    {name:"Luggage Carrier", price:7500},
    {name:"Suspension Upgrade", price:15000},
    {name:"Legal Slip-on Exhaust", price:12000},
    {name:"Ceramic Coating", price:8000},
    {name:"Auxiliary Touring Lights", price:6000}
];

const modsContainer = document.getElementById("mods");

modifications.forEach((mod, index) => {

    const item = document.createElement("div");
    item.className = "option";

    const label = document.createElement("label");
    label.htmlFor = "mod" + index;
    label.textContent = mod.name + " - " +
        mod.price.toLocaleString("en-IN");

    const checkbox = document.createElement("input");
    checkbox.type = "checkbox";
    checkbox.id = "mod" + index;
    checkbox.addEventListener("change", calculate);

    item.appendChild(label);
    item.appendChild(checkbox);
    modsContainer.appendChild(item);

});

function formatPrice(value) {
    return "₹" + value.toLocaleString("en-IN");
}

function chooseBike(name) {
    document.getElementById("bike").value = name;
    calculate();

    document.getElementById("builder").scrollIntoView({
        behavior: "smooth"
    });
}

function calculate() {

    const bike = document.getElementById("bike").value;
    const paint = document.getElementById("paint").value;

    const base = bikePrices[bike];
    const paintCost = paintPrices[paint];

    let modCost = 0;
    let selected = [];

    modifications.forEach((mod, index) => {

        const checkbox = document.getElementById("mod" + index);

        if (checkbox.checked) {
            modCost += mod.price;
            selected.push(mod);
        }

    });

    const total = base + paintCost + modCost;

    document.getElementById("bikeName").textContent = bike;
    document.getElementById("base").textContent = formatPrice(base);
    document.getElementById("paintCost").textContent = formatPrice(paintCost);
    document.getElementById("modCost").textContent = formatPrice(modCost);
    document.getElementById("total").textContent = formatPrice(total);

    const budget = Number(document.getElementById("budget").value) || 0;

    const status = document.getElementById("budgetStatus");

    if (budget === 0) {
        status.textContent = "Enter a budget to track your build.";
    } else if (total <= budget) {
        status.textContent = "✓ Within budget! Remaining: " +
            formatPrice(budget - total);
    } else {
        status.textContent = "⚠ Over budget by " +
            formatPrice(total - budget);
    }

    const list = document.getElementById("buildList");
    list.innerHTML = "";

    const paintItem = document.createElement("li");
    paintItem.textContent = paint;
    list.appendChild(paintItem);

    if (selected.length === 0) {
        const empty = document.createElement("li");
        empty.textContent = "No modifications selected.";
        list.appendChild(empty);
    } else {
        selected.forEach(mod => {
            const li = document.createElement("li");
            li.textContent = mod.name + " - " + formatPrice(mod.price);
            list.appendChild(li);
        });
    }

}

function resetBuild() {

    document.getElementById("bike").value = "Adventure Beast";
    document.getElementById("paint").value = "Factory Black";
    document.getElementById("budget").value = 500000;

    modifications.forEach((mod, index) => {
        document.getElementById("mod" + index).checked = false;
    });

    calculate();

}

function saveBuild() {

    const build = {
        bike: document.getElementById("bike").value,
        paint: document.getElementById("paint").value,
        budget: document.getElementById("budget").value,
        modifications: modifications.filter((mod, index) =>
            document.getElementById("mod" + index).checked
        ).map(mod => mod.name),
        total: document.getElementById("total").textContent
    };

    localStorage.setItem("bikeforgeBuild", JSON.stringify(build));

    alert("Your BIKEFORGE build has been saved!");

}

calculate();

</script>

</body>
</html>
