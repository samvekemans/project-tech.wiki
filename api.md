# API's
For this feature i used 2 API's. 1 Web API and 1 public API, they are both focussed on registering and feedback to the user.

## The web API
My web API is the URL API, for my feature is used the method createObjectURL with this method you can take a file, blob, or mediaSource object to create an object URL for. 
With this object URL you can show a preview of the image to your user. 
[[/images/web-api.png|api]]
### Here you can see the input if you press the green profile you can add your own picture once you have done that you will see this:
[[/images/web-api2.png|api]]
Now you can see a preview of your profile picture, now if you want to change it you can press it again and you can add another picture. 
### the code:
```
const img = document.querySelector('.img');

document.getElementById('pictureUser').addEventListener('change', (event) => {
  if (event.target.files.length !== 0) {
    const imgFile = event.target.files[0];
    const imgSrc = URL.createObjectURL(imgFile);
    img.src = imgSrc;
  }
});
profilePicture();
```
As you can see i take the img element, after this i put a event listener on the input element and i put down a arrow function. In this arrow function i pass the event and i check if there is actualy something uploaded (check if the user didn't press cancel). Than i take the imgFile and i make the img URL with the `createObjectURL()` method. And the last step is to pass the new src to the imgSrc. 


* What third party API's did you find that could be implemented in your project? Why did you choose your specific API? Based on documentation? Based on ease of use?
* Did the API hav exactly the data you were looking for or did you need to combine multiple API calls?
* How does the web API work?
* If you are using a third-party API how does it work? Do you need extensive authentication to interact with it?