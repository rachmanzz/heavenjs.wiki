# FORM SUBMIT
form submit not working in get method.

    <div control="webApp">
        <form action="http://url" method="post" h:submit="login">
            <input type="text" name="username" placeholder="username">
            <input type="password" name="pass" placeholder="password">
            <button type="submit">Login</button>
        </form>
    </div>
    
###javascript 

    var app= new heavenJS({
        control : "webApp"
    });
    
    app.form("login",{
      onReceive:function(data,status){
         console.log(data);
      }
    });
    