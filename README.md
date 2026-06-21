<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Wedding Invitation</title>

<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600&family=Poppins:wght@300;400;500&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Poppins',sans-serif;
    background:linear-gradient(135deg,#fff5e6,#fbe4d8);
    overflow-x:hidden;
}

.hero{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:20px;
}

.card{
    background:rgba(255,255,255,0.9);
    padding:50px 30px;
    border-radius:25px;
    box-shadow:0 15px 40px rgba(0,0,0,0.15);
    max-width:700px;
    width:100%;
    animation:fadeIn 2s ease;
}

.invite{
    color:#b8860b;
    font-size:22px;
    letter-spacing:3px;
    margin-bottom:15px;
}

h1{
    font-family:'Cinzel',serif;
    font-size:55px;
    color:#7a3e00;
    margin-bottom:10px;
}

.and{
    font-size:30px;
    color:#b8860b;
    margin:10px 0;
}

.date{
    margin-top:20px;
    font-size:22px;
    color:#444;
}

.details{
    margin-top:30px;
    line-height:2;
    color:#555;
}

.parents{
    margin-top:20px;
    font-size:18px;
}

.location{
    margin-top:25px;
    font-weight:600;
    color:#7a3e00;
}

.footer{
    margin-top:35px;
    color:#888;
}

@keyframes fadeIn{
    from{
        opacity:0;
        transform:translateY(30px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}
</style>
</head>

<body>

<section class="hero">
<div class="card">

<div class="invite">
WEDDING INVITATION
</div>

<p>Together with their families</p>

<h1>Rahul</h1>

<div class="and">&</div>

<h1>Ananya</h1>

<div class="parents">
Son of Mr. Rajesh Sharma & Mrs. Sunita Sharma
<br><br>
Daughter of Mr. Amit Verma & Mrs. Pooja Verma
</div>

<div class="date">
💍 Sunday, 15 February 2027
<br>
7:00 PM Onwards
</div>

<div class="location">
📍 The Grand Palace Banquet Hall<br>
Lucknow, Uttar Pradesh, India
</div>

<div class="details">
Join us as we celebrate our love,<br>
laughter and happily ever after.
</div>

<div class="footer">
With Love ❤️<br>
Rahul & Ananya
</div>

</div>
</section>

</body>
</html>
