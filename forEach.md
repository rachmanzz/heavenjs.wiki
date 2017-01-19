#Looping
Looping content to list ol ul, select element, or in table..


       <div control="app">
        <ul>
          <!--:
            ~forEach :: cars as list.
               <li>::list</li>
            ::end.
          :-->
        </ul>
       </div>


## javascript Instance
 
       var app = new heavenJS({
          control :"app",
          data :{cars:['avanza','inova']}
        });

## looping number ::loop{number}

            ~forEach :: cars as list.
               <li>::loop{1} ::list</li>
            ::end.