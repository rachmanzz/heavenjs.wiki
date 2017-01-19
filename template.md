#template
some special character not able rendering in heavenJS include ! symbol. template is option to expression your html element or content.

    var app = new heavenJS({
        control : "webApp",
        data:{
          book:{name:"management Book"}
        },
        template:{
          facebookLike : '<i class="icon-tumb-**"></i> ::book.name'
        }
    });


##innerHTML

    <div control="webApp">
        <div>
            <div stage="book">
                <!--:
                    return :: element.
                          ::$tpl{facebookLike}
                    ::end.
                 :-->
            </div>
        </div>
    </div>