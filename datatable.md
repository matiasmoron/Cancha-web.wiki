function tabla_horarios_especiales(){

    var edit = $("#tabla_especiales").data("edit");

    var data_table_config = {

        //configuracion AJAX
        "ajax" :{
            "url" : _base_url_+"index.php/supermercados/horario_sucursales_ajax/horarios_especiales",
            "dataSrc":"res"
        },
        "processing" : true,
        "deferRender": true,
        "searching"  : true,
        "pageLength" : 20, //la cantidad de filas que se muestran al principio
        "pagingType" : "full_numbers", //estilo de paginación (numeración de paginas, botones siguiente y anterior, etc.)
        "paging"     : true, //true para paginar la tabla
        "lengthMenu" : [20,50,120], //listado de opciones para el select de "Mostrar X registros"
        "order": [[0,'asc'],[1,'asc']], // Ordeno por fecha /id_local
        "columnDefs" : [
            {
                targets: 'nowrap',
                createdCell : function(td,cellData,rowData,row,col){
                    $(td).attr("nowrap","nowrap");
                }
            }
        ],

        "columns" :[
            { "data"    : "fecha",className:'text-center','type':'date-uk'}, // date-uk sirve para ordenar las fechas correctamente
            { "data"    : "id_local",className:'text-center'},
            { "defaultContent" : "n/a",className:'text-left',
                "render":function(data,type,full){
                    var toReturn="";
                    if(full.desde1 != null){
                        toReturn="de "+full.desde1+" a "+full.hasta1;
                    }
                    if(full.desde2 != null){
                        if(toReturn!="")
                            toReturn+=" y de "+full.desde2+" a "+full.hasta2;
                        else
                             toReturn="de "+full.desde2+" a "+full.hasta2;

                    }
                    if(toReturn==""){ 
                        toReturn="Se encuentra cerrada";
                    }

                    return toReturn;
                } 
            }
        ],
        "drawCallback": function( oSettings ) {
            $("#tabla_especiales_filter input").focus();
        },
    };

    if(edit){
        data_table_config.columns.push({ "defaultContent" : "n/a",bSortable:false,className:'text-center',
                "render":function ( data, type, full ) {
                    return "<i class='fa fa-trash text-120' data-fecha='"+full.fecha+"' data-local='"+full.id_local+"' aria-hidden='true'></i>";
                }
        });

        data_table_config.rowCallback = function(row,data,index){
            $('td',row).eq(3).addClass("hand");
            $('td',row).eq(3).attr("title","Eliminar horario");
        };
    }

    tabla = $("#tabla_especiales").DataTable(data_table_config);
    $("#tabla_especiales").css("width","100%");
}