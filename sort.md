
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
  <script>
    

function bubbleSort(arr){
 var i=arr.length;
   var tempExchangeVal;
   while(i>0){
   for(var j=0;j<i-1;j++){
	if(arr[j]>arr[j+1]){
		tempExchangeVal=arr[j];
		arr[j]=arr[j+1];
		arr[j+1]=tempExchangeVal;
	}
    }i--;
}return arr;}
 
var arr1=[3,4,2,3,1,5,3];
//
console.log(bubbleSort(arr1));
alert(bubbleSort(arr1));

  </script>
</body>

</html>
