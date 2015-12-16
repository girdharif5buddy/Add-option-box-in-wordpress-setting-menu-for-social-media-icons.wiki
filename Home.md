How use this  - 

Add on <?php $option = get_option( 'my_option_name' ); ?> on top of file.

And call field like -

 <?php echo $option[ 'copyright' ]; ?> 

or 

<?php
if ($option['facebook']!=''){
  	?>
  	 <a class=" facebook" href="<?php echo $option['facebook']; ?>"><i class="fa fa-facebook"></i></a> 
  	<?php
}

?>