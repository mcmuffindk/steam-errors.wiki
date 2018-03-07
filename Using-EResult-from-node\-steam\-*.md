You can use the Steam related error objects from the __node-steam-*__ that [DoctorMcKay](https://github.com/DoctorMcKay) have created.

An error object could look like this (_node-steam-trade-offer-manager_):

```js
{ Error: There was an error sending your trade offer.  Please try again later. (26)
    ...
  eresult: 26 }
```

### How to use Eresult
```js
steamErrors(errorObject.eresult, (err, result) => {
	if(err){
		throw err;
	}
	console.log(result);
});
```