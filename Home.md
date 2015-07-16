	// Убрать мета теги, которые повторяются от плагина aioseop

function theme_category_seo_title($title) {
  if ( is_category() ) {
    return apply_filters('aioseop_category_title', $title);
  } elseif (is_tax()  ) {
    return apply_filters('aioseop_tag_title', $title);
  } 
  elseif (is_tag()) {
    return apply_filters('aioseop_tag_title', $title);
  }
  

  return $title;
}
function theme_category_seo_decs($description) {
  if ( is_category() || is_tag() )
  	{ 
  		return '';
  	}
	else return $description;

}
function theme_tag_seo_keywords($keywords) {
  if (is_tag() )
  	{ 
  		return '';
  	}
	else return $keywords;
}
add_filter('aioseop_keywords', 'theme_tag_seo_keywords');
add_filter('aioseop_description', 'theme_category_seo_decs');
add_filter('aioseop_title', 'theme_category_seo_title');
