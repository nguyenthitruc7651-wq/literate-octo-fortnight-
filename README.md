<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Football Hub</title>

<style>
*{
    box-sizing:border-box;
    margin:0;
    padding:0;
}

body{
    font-family:Arial,Helvetica,sans-serif;
    background:#eef2f7;
    color:#172033;
    min-height:100vh;
}

.header{
    background:
        radial-gradient(circle at 80% 0%,#162a4d,#071426 55%);
    color:white;
    padding:28px 22px 34px;
    border-radius:0 0 28px 28px;
}

.header-inner{
    max-width:900px;
    margin:auto;
    position:relative;
}

.brand{
    display:flex;
    align-items:center;
    gap:15px;
}

.brand-icon{
    width:65px;
    height:65px;
    border-radius:19px;
    background:linear-gradient(145deg,#159cff,#0875df);
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:35px;
    box-shadow:0 8px 25px rgba(0,120,255,.25);
}

.brand h1{
    font-size:30px;
    font-weight:800;
}

.brand p{
    margin-top:5px;
    color:#8f9db4;
    font-size:15px;
}

.admin-small{
    position:absolute;
    right:0;
    top:0;
    width:44px;
    height:44px;
    border:0;
    border-radius:13px;
    background:#15243b;
    color:white;
    font-size:20px;
    cursor:pointer;
}

.container{
    max-width:900px;
    margin:auto;
    padding:28px 22px 50px;
}

.page-title{
    margin-bottom:22px;
}

.page-title h2{
    font-size:30px;
    margin-bottom:6px;
}

.page-title p{
    color:#7d899b;
    font-size:17px;
}

.competitions{
    display:flex;
    flex-direction:column;
    gap:16px;
}

.competition{
    background:white;
    border-radius:25px;
    padding:18px 20px;
    display:flex;
    align-items:center;
    gap:20px;
    box-shadow:0 5px 18px rgba(25,42,70,.08);
    cursor:pointer;
    transition:.18s;
}

.competition:hover{
    transform:translateY(-2px);
    box-shadow:0 9px 25px rgba(25,42,70,.13);
}

.comp-icon{
    width:75px;
    height:75px;
    border-radius:21px;
    background:#edf5ff;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:40px;
    flex-shrink:0;
}

.comp-info{
    flex:1;
}

.comp-info h3{
    font-size:21px;
    margin-bottom:7px;
}

.comp-status{
    color:#8a96a7;
    font-size:16px;
}

.dot{
    display:inline-block;
    width:10px;
    height:10px;
    border-radius:50%;
    background:#9aa7b9;
    margin-right:6px;
}

.dot.active{
    background:#20c878;
}

.arrow{
    font-size:32px;
    color:#99a5b4;
}


/* YEAR */

.year-page,
.group-page,
.match-page{
    display:none;
}

.back{
    border:0;
    background:transparent;
    color:#52647d;
    font-size:16px;
    cursor:pointer;
    margin-bottom:18px;
    padding:0;
}

.year-list{
    display:flex;
    flex-direction:column;
    gap:14px;
}

.year-card{
    background:white;
    padding:20px;
    border-radius:20px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    box-shadow:0 5px 18px rgba(25,42,70,.07);
    cursor:pointer;
}

.year-card h3{
    font-size:20px;
}

.year-card span{
    color:#8a96a7;
    font-size:14px;
}


/* GROUP */

.groups{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:15px;
}

.group-card{
    background:white;
    border-radius:20px;
    padding:19px;
    box-shadow:0 5px 18px rgba(25,42,70,.07);
    cursor:pointer;
}

.group-title{
    font-size:22px;
    font-weight:800;
    margin-bottom:13px;
}

.group-team{
    padding:9px 0;
    border-bottom:1px solid #edf0f4;
    font-size:15px;
}

.group-team:last-child{
    border-bottom:0;
}


/* MATCHES */

.matches{
    display:flex;
    flex-direction:column;
    gap:13px;
}

.match{
    background:white;
    border-radius:20px;
    padding:18px;
    box-shadow:0 5px 18px rgba(25,42,70,.07);
}

.match-date{
    color:#8995a6;
    text-align:center;
    font-size:13px;
    margin-bottom:13px;
}

.match-teams{
    display:grid;
    grid-template-columns:1fr 65px 1fr;
    align-items:center;
    text-align:center;
}

.team{
    font-weight:700;
}

.score{
    font-size:23px;
    font-weight:900;
}

.vs{
    color:#9aa6b6;
    font-size:12px;
}

.status{
    margin-top:12px;
    text-align:center;
    font-size:12px;
    color:#8490a2;
}

.status.live{
    color:#e83d4d;
    font-weight:bold;
}


/* MODAL */

.modal-bg{
    display:none;
    position:fixed;
    inset:0;
    background:rgba(4,10,20,.65);
    z-index:100;
    align-items:center;
    justify-content:center;
    padding:20px;
}

.modal{
    width:100%;
    max-width:430px;
    background:white;
    border-radius:22px;
    padding:24px;
}

.modal h2{
    margin-bottom:18px;
}

.input{
    width:100%;
    padding:12px;
    border:1px solid #d5dce6;
    border-radius:10px;
    margin-bottom:12px;
    outline:none;
}

.primary{
    background:#087cff;
    color:white;
    border:0;
    padding:12px 18px;
    border-radius:10px;
    font-weight:bold;
    cursor:pointer;
}

.secondary{
    background:#edf1f6;
    color:#263247;
    border:0;
    padding:12px 18px;
    border-radius:10px;
    cursor:pointer;
}


/* ADMIN */

.admin{
    display:none;
    position:fixed;
    inset:0;
    background:#07101d;
    color:white;
    z-index:200;
    overflow:auto;
}

.admin-header{
    padding:18px 20px;
    border-bottom:1px solid #233148;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.admin-header h2{
    color:#57a9ff;
}

.admin-content{
    max-width:1000px;
    margin:auto;
    padding:22px;
}

.admin-tabs{
    display:flex;
    gap:8px;
    overflow:auto;
    margin-bottom:20px;
}

.admin-tabs button{
    white-space:nowrap;
    background:#121d2e;
    border:1px solid #27364e;
    color:#b7c1d0;
    padding:10px 14px;
    border-radius:9px;
    cursor:pointer;
}

.admin-tabs button.active{
    background:#087cff;
    color:white;
}

.admin-section{
    display:none;
}

.admin-section.active{
    display:block;
}

.admin-card{
    background:#101b2b;
    border:1px solid #25344b;
    padding:17px;
    border-radius:14px;
    margin-bottom:12px;
}

.admin-card strong{
    display:block;
    margin-bottom:10px;
}

.admin-card input,
.admin-card select{
    width:100%;
    background:#0b1422;
    color:white;
    border:1px solid #2a3950;
    padding:10px;
    border-radius:8px;
    margin-bottom:8px;
}

.row{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:10px;
}

.danger{
    background:#4c2027;
    color:#ff8792;
    border:0;
    padding:8px 11px;
    border-radius:8px;
    cursor:pointer;
}

.small{
    font-size:12px;
    padding:8px 11px;
}

.error{
    color:#ed5c6a;
    font-size:13px;
    display:none;
    margin-top:8px;
}


@media(max-width:600px){

    .header{
        padding:23px 20px 30px;
    }

    .brand-icon{
        width:58px;
        height:58px;
        font-size:31px;
    }

    .brand h1{
        font-size:25px;
    }

    .brand p{
        font-size:14px;
    }

    .admin-small{
        width:39px;
        height:39px;
        font-size:17px;
    }

    .container{
        padding:26px 22px;
    }

    .page-title h2{
        font-size:29px;
    }

    .competition{
        padding:17px;
        border-radius:23px;
        gap:16px;
    }

    .comp-icon{
        width:65px;
        height:65px;
        font-size:34px;
    }

    .comp-info h3{
        font-size:19px;
    }

    .comp-status{
        font-size:14px;
    }

    .arrow{
        font-size:28px;
    }

    .groups{
        grid-template-columns:1fr;
    }

    .row{
        grid-template-columns:1fr;
    }
}
</style>
</head>

<body>


<!-- ================= HEADER ================= -->

<header class="header">

    <div class="header-inner">

        <div class="brand">

            <div class="brand-icon">
                ⚽
            </div>

            <div>
                <h1>Football Hub</h1>
                <p>Lịch thi đấu & thông tin bóng đá</p>
            </div>

        </div>

        <!-- NÚT ADMIN NHỎ -->

        <button
            class="admin-small"
            onclick="openLogin()"
            title="Admin">
            🔒
        </button>

    </div>

</header>


<main class="container">


<!-- ================= HOME ================= -->

<section id="homePage">

    <div class="page-title">

        <h2>Giải đấu</h2>

        <p>
            Chọn giải đấu để xem lịch thi đấu
        </p>

    </div>

    <div
        class="competitions"
        id="competitionList">
    </div>

</section>


<!-- ================= YEAR PAGE ================= -->

<section id="yearPage">

    <button class="back" onclick="goHome()">
        ← Quay lại
    </button>

    <div class="page-title">

        <h2 id="yearTitle">
            FIFA World Cup
        </h2>

        <p>
            Chọn kỳ World Cup
        </p>

    </div>

    <div
        class="year-list"
        id="yearList">
    </div>

</section>


<!-- ================= GROUP PAGE ================= -->

<section id="groupPage">

    <button class="back" onclick="showYears()">
        ← Quay lại
    </button>

    <div class="page-title">

        <h2 id="groupTitle">
            World Cup 2026
        </h2>

        <p>
            Chọn bảng đấu
        </p>

    </div>

    <div
        class="groups"
        id="groups">
    </div>

</section>


<!-- ================= MATCH PAGE ================= -->

<section id="matchPage">

    <button class="back" onclick="showGroups()">
        ← Quay lại
    </button>

    <div class="page-title">

        <h2 id="matchTitle">
            Bảng A
        </h2>

        <p id="matchTeams"></p>

    </div>

    <div
        class="matches"
        id="matches">
    </div>

</section>

</main>


<!-- ================= LOGIN ================= -->

<div
    class="modal-bg"
    id="loginModal">

    <div class="modal">

        <h2>🔒 Admin</h2>

        <input
            class="input"
            id="password"
            type="password"
            placeholder="Mật khẩu">

        <button
            class="primary"
            onclick="login()">
            Đăng nhập
        </button>

        <button
            class="secondary"
            onclick="closeLogin()">
            Hủy
        </button>

        <div
            class="error"
            id="loginError">
            Mật khẩu không đúng.
        </div>

    </div>

</div>


<!-- ================= ADMIN ================= -->

<div
    class="admin"
    id="adminPanel">

    <div class="admin-header">

        <h2>⚙ Admin Panel</h2>

        <button
            class="secondary"
            onclick="closeAdmin()">
            Đóng
        </button>

    </div>


    <div class="admin-content">

        <div class="admin-tabs">

            <button
                class="active"
                onclick="adminTab('competitions',this)">
                Giải đấu
            </button>

            <button
                onclick="adminTab('groupsAdmin',this)">
                Bảng đấu
            </button>

            <button
                onclick="adminTab('matchesAdmin',this)">
                Trận đấu
            </button>

        </div>


        <!-- GIẢI ĐẤU -->

        <section
            class="admin-section active"
            id="competitionsAdmin">

            <h3>Quản lý giải đấu</h3>

            <br>

            <div id="adminCompetitions"></div>

        </section>


        <!-- BẢNG -->

        <section
            class="admin-section"
            id="groupsAdmin">

            <h3>Quản lý bảng World Cup</h3>

            <br>

            <select
                class="input"
                id="adminYear"
                onchange="renderAdminGroups()">
            </select>

            <div id="adminGroups"></div>

        </section>


        <!-- TRẬN -->

        <section
            class="admin-section"
            id="matchesAdmin">

            <h3>Quản lý trận đấu</h3>

            <br>

            <select
                class="input"
                id="matchYear"
                onchange="renderAdminMatchGroups()">
            </select>

            <select
                class="input"
                id="matchGroup"
                onchange="renderAdminMatches()">
            </select>

            <button
                class="primary"
                onclick="addMatch()">
                + Thêm trận
            </button>

            <br><br>

            <div id="adminMatches"></div>

        </section>

    </div>

</div>


<script>

/* =====================================================
   CẤU HÌNH
===================================================== */

const PASSWORD = "174215";


/* =====================================================
   GIẢI ĐẤU
===================================================== */

let competitions =
JSON.parse(localStorage.getItem("competitions")) || [

    {
        id:"worldcup",
        name:"FIFA World Cup",
        icon:"🌍",
        active:true,
        type:"worldcup"
    },

    {
        id:"asiancup",
        name:"AFC Asian Cup",
        icon:"🌍",
        active:true,
        type:"other"
    },

    {
        id:"euro",
        name:"UEFA EURO",
        icon:"🇪🇺",
        active:true,
        type:"other"
    },

    {
        id:"ucl",
        name:"UEFA Champions League",
        icon:"🏆",
        active:true,
        type:"other"
    },

    {
        id:"uel",
        name:"UEFA Europa League",
        icon:"🏆",
        active:true,
        type:"other"
    },

    {
        id:"uecl",
        name:"UEFA Conference League",
        icon:"🏆",
        active:true,
        type:"other"
    }

];


/* =====================================================
   WORLD CUP DATA
===================================================== */

let worldCup =
JSON.parse(localStorage.getItem("worldCup")) || {

2026:{
    A:["Mexico","South Africa","Korea Republic","Czechia"],
    B:["Canada","Bosnia and Herzegovina","Qatar","Switzerland"],
    C:["Brazil","Morocco","Haiti","Scotland"],
    D:["USA","Paraguay","Australia","Türkiye"],
    E:["Germany","Curaçao","Côte d'Ivoire","Ecuador"],
    F:["Netherlands","Japan","Sweden","Tunisia"],
    G:["Belgium","Egypt","IR Iran","New Zealand"],
    H:["Spain","Cabo Verde","Saudi Arabia","Uruguay"],
    I:["France","Senegal","Iraq","Norway"],
    J:["Argentina","Algeria","Austria","Jordan"],
    K:["Portugal","Congo DR","Uzbekistan","Colombia"],
    L:["England","Croatia","Ghana","Panama"]
},

2022:{
    A:["Qatar","Ecuador","Senegal","Netherlands"],
    B:["England","Iran","USA","Wales"],
    C:["Argentina","Saudi Arabia","Mexico","Poland"],
    D:["France","Australia","Denmark","Tunisia"],
    E:["Spain","Costa Rica","Germany","Japan"],
    F:["Belgium","Canada","Morocco","Croatia"],
    G:["Brazil","Serbia","Switzerland","Cameroon"],
    H:["Portugal","Ghana","Uruguay","Korea Republic"]
},

2018:{
    A:["Russia","Saudi Arabia","Egypt","Uruguay"],
    B:["Portugal","Spain","Morocco","Iran"],
    C:["France","Australia","Peru","Denmark"],
    D:["Argentina","Iceland","Croatia","Nigeria"],
    E:["Brazil","Switzerland","Costa Rica","Serbia"],
    F:["Germany","Mexico","Sweden","Korea Republic"],
    G:["Belgium","Panama","Tunisia","England"],
    H:["Poland","Senegal","Colombia","Japan"]
},

2014:{
    A:["Brazil","Croatia","Mexico","Cameroon"],
    B:["Spain","Netherlands","Chile","Australia"],
    C:["Colombia","Greece","Côte d'Ivoire","Japan"],
    D:["Uruguay","Costa Rica","England","Italy"],
    E:["Switzerland","Ecuador","France","Honduras"],
    F:["Argentina","Bosnia and Herzegovina","Iran","Nigeria"],
    G:["Germany","Portugal","Ghana","USA"],
    H:["Belgium","Algeria","Russia","Korea Republic"]
}

};


/* =====================================================
   MATCH DATA
===================================================== */

let matches =
JSON.parse(localStorage.getItem("matches")) || {};


/* =====================================================
   SAVE
===================================================== */

function save(){

    localStorage.setItem(
        "competitions",
        JSON.stringify(competitions)
    );

    localStorage.setItem(
        "worldCup",
        JSON.stringify(worldCup)
    );

    localStorage.setItem(
        "matches",
        JSON.stringify(matches)
    );

}


/* =====================================================
   HOME
===================================================== */

function renderCompetitions(){

    const box =
        document.getElementById("competitionList");

    box.innerHTML = "";

    competitions
    .filter(c=>c.active)
    .forEach(comp=>{

        const card =
            document.createElement("div");

        card.className = "competition";

        card.onclick = () =>
            openCompetition(comp);

        card.innerHTML = `

            <div class="comp-icon">
                ${comp.icon}
            </div>

            <div class="comp-info">

                <h3>
                    ${comp.name}
                </h3>

                <div class="comp-status">

                    <span class="dot active"></span>

                    ${comp.type==="worldcup"
                        ?"Có lịch thi đấu"
                        :"Chưa diễn ra"}

                </div>

            </div>

            <div class="arrow">
                ›
            </div>
        `;

        box.appendChild(card);

    });

}


/* =====================================================
   MỞ GIẢI
===================================================== */

let selectedYear = null;
let selectedGroup = null;


function openCompetition(comp){

    if(comp.type === "worldcup"){

        hideAll();

        document.getElementById("yearPage")
            .style.display = "block";

        document.getElementById("yearTitle")
            .textContent = comp.name;

        renderYears();

    }else{

        alert(
            comp.name +
            " đã được tạo sẵn giao diện. Có thể thêm dữ liệu trong Admin."
        );

    }

}


/* =====================================================
   YEARS
===================================================== */

function renderYears(){

    const list =
        document.getElementById("yearList");

    list.innerHTML = "";

    Object.keys(worldCup)
    .sort((a,b)=>b-a)
    .forEach(year=>{

        const card =
            document.createElement("div");

        card.className = "year-card";

        card.onclick = () =>
            openYear(year);

        card.innerHTML = `

            <div>

                <h3>
                    FIFA World Cup ${year}
                </h3>

                <span>
                    Xem bảng đấu & lịch thi đấu
                </span>

            </div>

            <div class="arrow">
                ›
            </div>
        `;

        list.appendChild(card);

    });

}


/* =====================================================
   GROUPS
===================================================== */

function openYear(year){

    selectedYear = year;

    hideAll();

    document.getElementById("groupPage")
        .style.display = "block";

    document.getElementById("groupTitle")
        .textContent =
        "FIFA World Cup " + year;

    renderGroups();

}


function renderGroups(){

    const box =
        document.getElementById("groups");

    box.innerHTML = "";

    const groups =
        worldCup[selectedYear];

    Object.entries(groups)
    .forEach(([letter,teams])=>{

        const card =
            document.createElement("div");

        card.className = "group-card";

        card.onclick = () =>
            openGroup(letter);

        card.innerHTML = `

            <div class="group-title">
                Bảng ${letter}
            </div>

            ${teams.map(team=>`

                <div class="group-team">
                    ${team}
                </div>

            `).join("")}

        `;

        box.appendChild(card);

    });

}


/* ====
