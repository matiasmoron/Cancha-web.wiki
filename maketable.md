
/**
 * Construye una tabla en html asignando los valores pasado por parámetros.
 *
 * @author Alejo E. Rojas
 *
 * @param @attribute args : Object - Un objeto con el contenido:
 *                        {
 *                          @optional header   (*)  array : contenido del header
 *                                                          - String - Titulo de la columna
 *                                                          - Obj.:{
 *                                                                  @optional text    : Titulo de la columna
 *                                                                  @optional class   : Clase del td thead.
 *                                                                  @optional title   : Title del td thead.
 *                                                                  @optional data    : Adicional para el td thead. (String de cualquier atributo aceptado en el tag)
 *                                                                  @optional colname : - int -> posición de la columna del Objeto Contenido.
 *                                                                                        - string -> Nombre de la columna del Objeto Contenido.
 *                                                                                        - array -> Nombres de las columnas del Objeto Contenido
 *                                                                                                   y/o array de string de cocatenación.
 *                                                                  @optional render    : Permite definir el contenido de la columna según una función con parametros (col_data, row_data).
 *                                                                                        Si está definido no se consideran las variables si es un objeto la columna ni las funciones
 *                                                                                        process...Column().
 *                                                                  @optional colclass  : Clase de la columna en el tbody.
 *                                                                                        También puede ser una función similar a render, debe retornar un string.
 *                                                              }
 *                          @attribute content (*)  array : contenido del body de la tabla
 *                                                          - String : Contenido Html de td
 *                                                          - Obj.:{
 *                                                                  @optional text    : Contenido del td
 *                                                                  @optional class   : Clase del td
 *                                                                  @optional title   : title del td
 *                                                                  @optional data    : Adicional para el td (String de cualquier atributo aceptado en el tag)
 *                                                              }
 *                        }
 *                          (*) Cada elemento puede ser un Objeto{class,title,data{},text} o simplemente el texto del contenido.
 *
 * @param @optional target: Mixed - obj, id table, o id del container donde debe ir la tabla.
 *
 * @param @optional methods: Object - Métodos para manipular datos en los ciclos de armado.
 *                         {
 *                               addRowData     : function(row_data, i_row)
 *                               addRowClass    : function(row_data, i_row)
 *                               addColumnClass : function(col_data, i_col, row_data, i_row)
 *                               addColumnData  : function(col_data, i_col, row_data, i_row)
 *                         }
 *
 * @return Mixed - Si no se pasa el parámetro target retorna el string html interno de la tabla (sin los tags '<table>').
 *                 Sino realiza un append de la tabla al Objeto o al objeto del string ID pasado (que puede ser una tabla o no) 
 */
function makeTable(args, target, methods){

	var header      = defaultFor(args.header,null);
	var content     = defaultFor(args.content,"");
	var filas       = defaultFor(args.filas,0);
	var target      = defaultFor(target,"");

	var addRowData = function(row_data, i_row){ return "";};
	var addRowClass = function(row_data, i_row){ return "";};
	var addColumnClass = function(col_data, i_col, row_data, i_row){ return "";};
	var addColumnData = function(col_data, i_col, row_data, i_row){ return "";};
	var processSimpleColumn = function(col_data, i_col, row_data, i_row){ return col_data;};
	var processObjectColumn = function(col_text, col_data, i_col, row_data, i_row){ return col_text;};
	if(methods != null){
		addRowData = (typeof methods.addRowData == 'function')? methods.addRowData : function(d,i){ return ""; };
		addRowClass = (typeof methods.addRowClass == 'function')? methods.addRowClass : function(d,i){ return ""; };
		addColumnClass = (typeof methods.addColumnClass == 'function')? methods.addColumnClass : function(d,ci,r,ri){ return ""; };
		addColumnData = (typeof methods.addColumnData == 'function')? methods.addColumnData : function(d,ci,r,ri){ return ""; };
		processSimpleColumn = (typeof methods.processSimpleColumn == 'function')? methods.processSimpleColumn : function(c,ci,r,ri){ return c; };
		processObjectColumn = (typeof methods.processObjectColumn == 'function')? methods.processObjectColumn : function(td,d,ci,r,ri){ return td; };
	}

	var table = "";

	var colclass = [];
	var colnames = [];
	var colrender = [];

	var hide_head = true;

	if(header != null){
		table = "<thead><tr>";
		$.each(header, function(key, value){
			if( isObject(value) ){
				var contenido = defaultFor(value.text,"");
				var columna   = defaultFor(value.colname,"");
				var clase     = defaultFor(value.class,"");
				var clase_col = defaultFor(value.colclass,"");
				var titulo    = defaultFor(value.title,"");
				var data      = defaultFor(value.data,{});
				var render    = defaultFor(value.render, null);

				// Clase para aplicar a la columna
				colclass.push(clase_col);
				colnames.push(columna);
				colrender.push(render);

				table += "<th class='" + clase + "' title='" + titulo + "'";
				if ((data.length > 0) || (! $.isEmptyObject(data)) ){
					if( data.length > 0 ){
						for(var j=0; j<data.length; j++)
							table += " data-" + data[j].name + "='" + data[j].value + "'";
					}else{
						table += " data-" + data.name + "='" + data.value + "'";
					}
				}
				table += ">" + contenido + "</th>";
				hide_head = false;
			}else{
				colclass.push("");
				if(isNaN(value)){
					colnames.push("");
					hide_head = false;
					table += "<th>" + value + "</th>";
				}else{
					colnames.push(value);
					table += "<th>&nbsp;</th>";
				}
			}
		});

		if(hide_head)
			table = "";
		else
			table += "</tr></thead>";

	}else{
		
		if(typeof content == 'object'){
			$.each(content, function(row, value){
				if(typeof content == 'object')
					filas = Object.keys(value).length;
				else
					filas = value.length;

				return false;
			});
		}

		for(var i=0; i<filas; i++){
			colclass.push("");
			colnames.push("");
		}
	}

	table += "<tbody>";

	var par = true;
	var cls = '';
	var td = null;
	var txt = '';
	var id_col = 0;

	$.each(content, function(id_row, row){

		cls = (par)? 'par ' : 'impar ';
		cls += addRowClass(row, id_row);

		par = !par;
		table += "<tr class='" + cls + "' " + addRowData(row, id_row) + ">";

		var keys = Object.keys( row );

		for(id_col=0; id_col<colnames.length; id_col++){

			if(isNaN(parseInt(colnames[id_col]))){
				if($.isArray(colnames[id_col])){
					col = "";
					for(var k=0; k < colnames[id_col].length; k++){
						if($.isArray(colnames[id_col][k]))
							col+= colnames[id_col][k].join("");
						else
							col+= (colnames[id_col][k] != "" && colnames[id_col][k] != null)? row[colnames[id_col][k]] : row[keys[k]];
					}
				}else{
					col = (colnames[id_col] != "" && colnames[id_col] != null)? row[colnames[id_col]] : row[keys[id_col]];
				}
			}else{
				col = row[keys[colnames[id_col]]];
			}

			cls = (typeof colclass[id_col] == 'function')? colclass[id_col](col, row) : colclass[id_col];
			cls += " " + addColumnClass(col, id_col, row, id_row);

			if(colrender[id_col] == null){
				if( isObject(col) ){
					cls           = defaultFor(col.class,"") + " " + cls;
					var titulo    = defaultFor(col.title,"");
					var data      = defaultFor(col.data, {});
					col            = processObjectColumn(defaultFor(col.text, ""), col, id_col, row, id_row);
					
					if(titulo === ''){
						table += "<td class='" + cls + "'";
					}
					else{
						table += "<td class='" + cls + "' title='" + titulo + "'";
					}

					if ((data.length > 0) || (! $.isEmptyObject(data)) ){
						if( data.length > 0 ){
							for(var j=0; j<data.length; j++)
								table += " data-" + data[j].name + "='" + data[j].value + "'";
						}else{
							table += " data-" + data.name + "='" + data.value + "'";
						}
					}
				}else{
					col = processSimpleColumn(col, id_col, row, id_row);
					table += "<td class='" + cls + "'";
				}
			}else{
				col = colrender[id_col](col, row);
				table += "<td class='" + cls + "'";
			}

			table += " " + addColumnData(col, id_col, row, id_row) + ">" + col + "</td>";
		}

		table += "</tr>";
	});
	table += "</tbody>";

	if($.type(target) === 'object'){
		$(target).html("<table>" + table + "</table>");
	}else{
		if(target != ""){
			if(target == '<table>'){
				return "<table>" + table + "</table>";
			}
			if(! $("#" + target).prev().is("table") ){
				table = "<table>" + table + "</table>";
			}
			$("#" + target).html(table);
		}else{
			return table;
		}
	}
}