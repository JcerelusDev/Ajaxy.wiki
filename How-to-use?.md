#### How to use it ?

It is very easy to work with this tiny library.

First you need to call the ajaxy method .

Then use the output method and the rest depends on you.

###### Example : 

```javascript
var result = document.querySelector("#result");
var url ="src/info.json"


async function getCarInfo(){
var resp = await Ajaxy("get",url)
var data = await JSON.parse(resp)

data.cars.forEach(function(car){
result.innerHTML += 
car.brand +"&nbsp; &nbsp;"+car.year+"&nbsp; &nbsp;"+car.speed+"<br/>"
})

}

getCarInfo()

```

#### get is the method
 it could be 
#### post 
depending on what you want to achieve.

You can see the entire example in the example folder within the repository.