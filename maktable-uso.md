  var headers = [
                            {text: "Útil faltante",class:'text-left nowrap'},
                            {text: "Último vez realizado",class:'text-center nowrap'}
                    ];

                    var body = [];
                    $(res).each(function(i,util){

                        body[body.length] = [
                            {text: util.util+"- "+util.tipo_util,class:'text-left nowrap'},
                            {text: util.fecha,class:'text-center'}
                        ];
                    });

                    makeTable(
                            {header: headers, content: body},
                            $("#t_checklist_faltantes")
                        );