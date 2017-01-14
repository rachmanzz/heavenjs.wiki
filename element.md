# heavenJS Beta

### heavenJS innerHTML
    <div control="webApp">
        <div>
            <div stage="book">
                <!--:
                    return :: element.
                        <p>hallo,.. I am heavenJS,.. now I am read a ::book.name</p>
                    ::end.
                 :-->
            </div>
        </div>
    </div>
    

### heavenJS call in JavaScript

    var hv = new heavenJS({
        control : "webApp",
        data:{
          cars:["inova","Jazz"],
          book:{name:"management Book"}
        }
    });
    