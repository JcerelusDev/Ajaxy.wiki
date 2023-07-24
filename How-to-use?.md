#### How to use it ?

It is very easy to work with this tiny library.

You need to call the Ajaxy method inside of an asynchronous function then use the await keyword.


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

### Important 
if you are fetching file like html you don't need to parse the json, because there's no json


#### Example for html fetching

```javascript
var result = document.querySelector("#result");
var url ="adminpage.html"


async function renderPage(){
var pageFetched = await Ajaxy("get",url)

result.innerHTML = pageFetched


renderPage()


```

#### get is the method
 it could be 
#### post 
depending on what you want to achieve.

You can see the entire example in the example folder within the repository.