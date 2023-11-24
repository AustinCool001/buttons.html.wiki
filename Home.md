Welcome to the buttons.html wiki!
<style>
    .subscribe-button{
        background-color: rgb(200, 0, 0);
        color: white;
        border: none;
        /* 
        height: 36px;
        width: 105px;
        */
        padding-top: 9px;
        padding-bottom: 9px;
        padding-left: 16px;
        padding-right: 16px;
        border-radius: 2px;
        cursor: pointer;
        margin-right: 8px;
        
        transition: background-color 0.15s,
    color 0.15s;
    }



.subscribe-button:hover {
    background-color: green;
    }

.subscribe-button:active{
    background-color: blue;
}
    .join-button{
        background-color: white;
        border-color: rgb(17, 17, 95);
        border-style: solid;
        border-width: 1px;
        color:rgb(17, 17, 95);
        padding-top: 8px;
        padding-bottom: 8px;
        padding-left: 16px;
        padding-right: 16px;
        border-radius: 2px;
        border-radius: 2px;
        cursor: pointer;
    }
    .join-button:hover{
        background-color: yellow;
    }
    .join-button:active{
    background-color: blue;
}
.tweet-button{
    background-color: blue;
    color: white;
    border: none;
    padding-top: 8px;
        padding-bottom: 8px;
        padding-left: 16px;
        padding-right: 16px;
    border-radius: 8px;
    font-weight: bold;
    font-size: 15px;
    cursor; pointer;
    margin-left: 8px;
    
}
.tweet-button:hover{
    box-shadow: 10px 10px 10px rgba(0, 0, 0, 0.15);
    }
</style>

<button class="subscribe-button">
    SUBSCRIBE
</button>

<button class="join-button">
    JOIN
</button>

<button class="tweet-button">
    TWEET
</button>