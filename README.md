<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>E-commerce Navbar</title>
    <link rel="stylesheet" href="./external.css">
</head>
<body>

    <div class="outer">

        <header>
            <div class="logo">Shop<span>Smart</span></div>
              <div class="search">
                <input type="text" placeholder="Search products">
                <button>Search</button>
            </div>

            <div class="cart">
                🛒 Cart
            </div>
            <nav>
                <a href="#">Home</a>
                <a href="#">Products</a>
                <a href="#">Categories</a>
                <a href="#">About us</a>
                <a href="#">Contact us</a>
            </nav>
          
        </header>


    </div>
    .outer{
    width: 100%;
    border: 2px solid black;
}

header{
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: rgb(10, 40, 114);
    padding: 15px;
}

.logo{
    font-size: 25px;
    color: rgb(255, 255, 255);
}

.logo span{
    color: rgb(255, 255, 255);
}

nav{
    display: flex;
    gap: 25px;
}

nav a{
    text-decoration: none;
    color: rgb(255, 255, 255);
    font-size: 18px;
}

.buttons a{
    display: inline-block;
    text-decoration: none;
    background-color: rgb(30, 15, 123);
    padding: 8px;
    color: rgb(255, 255, 255);
}


/* Mobile View */
@media screen and (max-width: 600px){

    header{
        flex-direction: column;
        gap: 15px;
    }

    nav{
        flex-direction: column;
        align-items: center;
    }

}

</body>
</html>
