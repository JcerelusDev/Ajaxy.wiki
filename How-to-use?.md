##### How to use it ?

It is very easy to work with this tiny library.

First you need to call the ajaxy method .

Then use the output function and the rest depends on you.

###### Example : 

```javascript
ajaxy("src/info.json","text")

function output(resp){
 datas = JSON.parse(resp)
for(data of datas.cars){
document.write(" Brand : "+data.brand+"<br>" +" Year : "+data.year+ "<br>"+" Speed : "+data.speed +"<br><br><br>")

}


```

You can see the entire example in the example folder within the repository.