    //collapse
    $("#panel_info_derecho").click(function(e){
        e.preventDefault();
        var cont = $(".cuerpo_info");
        cont.toggle("blind","",700);
        if(cont.css('display') == 'block'){
            $("i", this).toggleClass("fa-arrow-circle-down fa-arrow-circle-up");
            $(this).attr("title","Haga click para cerrar el panel informativo");
        }
        else{
            $("i", this).toggleClass("fa-arrow-circle-up fa-arrow-circle-down");  
            $(this).attr("title","Haga click para desplegar el panel informativo");
        }
    });