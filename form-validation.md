# form validation

    var app= new heavenJS({
        control : "webApp"
    });
    
    app.form("login",
    {
    before:function(data){
        this.validation({
            username : "required|min:4",
            pass: "required|min:8|max:12"
        });
    },
     readyState : function(){
        this.onReceive = function(res,status){
        }
        if(this.notValid){ // if validation is error
           console.log(this.validateError);
        }
     }
    }
    );

### validation rules

      min : minimum length of field data,
      max : maximum length of dield data,
      required : data is required
      eq : equal or same 
      [a-z] : validation support simple regex
    