//NO vaan en el document ready, van sueltos
$(window).load(footerPosition);
$(window).scroll(footerPosition);
$(window).on("resize", footerPosition);
$(document).on("resize", footerPosition);


function footerPosition() {
	if($("main").length){
		var hcont = $("main").offset().top + $("main").outerHeight(true) + $("footer").outerHeight(true);
		if(hcont > $(window).height()){
			$("footer").css({'position' : 'relative'});
		}else{
			$("footer").css({'position' : 'absolute'});
		}
	}else{
		var footer_bottom = $("footer").offset().top + foot_height;
		var win_height = $(window).height();

		if (footer_bottom < win_height) {
			$("footer").css({
				'position' : 'absolute'
			});
		}

		var doc_height = document.documentElement.scrollHeight - $("footer").outerHeight(true);
		if(doc_height > $(window).height()) {
			$("footer").css({
				'position' : 'relative'
			});
		}
	}
}