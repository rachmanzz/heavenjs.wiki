#load static template
this template work if need to import from other source, or if html comment is deleted by back-end framework

usage : 

      heavenJS.load({template : function(){
           return `<div id="app">
                      this is a static template
                      <!--:
                         ~forEach :: cars as list.
                               here return of ::list
                         ::end.
                      :-->
                   </div>`
      }})
      
      new heavenJS({
         control : 'app',
         data : {cars : ['jazz','lamborghini']}
      })

      
base html
     
     <div control="app"></div>