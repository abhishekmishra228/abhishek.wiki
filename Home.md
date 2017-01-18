

/***** Code for star( * ) piramyd  *******/

for( $i=0;$i <4 ; $i++ ){

  for( $j=4;$j>$i+1;$j-- ){
    
     print("&nbsp;");
      
    }
  
  for( $k=0;$k<=$i;$k++ ){
    
      print("*" );
    
    }
  
  for( $l=1;$l<=$i;$l++ ){
    
     print("*");
    
    }
  
  echo '<br/>';

}

/****  code for 

   *
  ***
 *****
  ***
   *
   
This type of pattern ********/

for( $i=0;$i <4 ; $i++ ){

  for( $j=4;$j>$i+1;$j-- ){
    
     print("&nbsp;");
      
    }
  
  for( $k=0;$k<=$i;$k++ ){
    
      print("*" );
    
    }
  
  for( $l=1;$l<=$i;$l++ ){
    
     print("*");
    
    }
  
  echo '<br/>';

}
for( $i=1;$i <4 ; $i++ ){
	
  for( $k=1;$k<=$i;$k++ ){
    
      print("&nbsp;" );
    
    }
	for( $j=$i;$j<4;$j++ ){
	
		print("*");
	}
	for( $m=$i ;$m<3;$m++ ){
	
		print("*");
	}
  
  echo '<br/>';

}


/***** Code for finding third largest number in array ********/

<?php
$arr = array(12,5,7,4,8,11,9,32,13,2);
$largest1 = 0; 
$largest2 = 0; 
$largest3 =0;
for( $i=0;$i<sizeof($arr);$i++ ){
	
	if( $arr[$i] > $largest1 ){
	
		$largest3 = $largest2;
		$largest2 = $largest1;
		$largest1 = $arr[$i];
	} else if( $arr[$i] > $largest2 ){
	
		$largest3 = $largest2;
		$largest2 = $arr[$i];
	} else if ( $arr[$i] > $largest3 ){
	
		$largest3 = $arr[$i];
	}
}
echo $largest1;
echo $largest2;
echo $largest3;

/**** Code for reverse a number  ***********/

$num = 1321;
$rev = 0;
$rem = 0;
while( $num > 1 ){
    
	//echo 1;
	$rem = $num % 10;
	$rev = $rev*10 + $rem;
	$num = $num / 10;
}
echo $rev;

/********* Code for multiplication without using * ( asterisk ) ********/

function mul( $num1 , $num2 ){

	$mul = 0;
	for( $i = 0;$i< $num2;$i++ ){
	
		$mul = $mul + $num1;
	}
	return $mul;
}
$val = mul( 5,4 );
echo $val;


/******** Code for reverse string  ***********/

$val = "Abhishek";
$new = "";
$len = strlen( $val );
for( $i=0;$i<=$len;$i++ ){

	if( ($len + 1) - $i != '' ){
	
		$new = $new.$val[$len - $i];
	}
}
echo $new;

/*********** Code for sorting in array ( Bubble Sort ) ************/

$arr = array( 2,8,9,4,5,1 );
$n = sizeof( $arr );
for( $i=0;$i<$n;$i++ ){

  for( $j=0;$j<$n-$i;$j++ ){
  
      if( $arr[$j] > $arr[$j+1] ){
            
        $temp = $arr[$j];
        $arr[$j] = $arr[$j+1];
        $arr[$j+1] = $temp;
      }
  }
}
print_r( $arr );
