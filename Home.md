# Welcome to the ICP4 wiki!
## TASK-1-Hover Image
When we hover over one of the image from the list below, It should be displayed in the box with the text over it.


![](https://github.com/ManeeshaKondisetty/ICP4/blob/main/Hover/Wiki_Imgs/img1.png)

When we hover over one of the three images in the bottom. The box on top will display the image along with text over it.

![](https://github.com/ManeeshaKondisetty/ICP4/blob/main/Hover/Wiki_Imgs/img2.png)

**Approach:**
On hover of the image, we will insert srource :
   
`    document.getElementById("image").style.backgroundImage = 'url('+document.getElementById(previewPic.id).src+')';`
    `document.getElementById("image").innerHTML=document.getElementById(previewPic.id).alt;`

On mouse out, we will remove the source :

    `document.getElementById("image").style.backgroundImage = '';`
    `document.getElementById("image").innerHTML="Hover over an image \n below to display here.";`

Source code: [JavaScript](https://github.com/ManeeshaKondisetty/ICP4/blob/main/Hover/hover.js)

Source code: [HTML](https://github.com/ManeeshaKondisetty/ICP4/blob/main/Hover/hover.html)

Source code: [CSS](https://github.com/ManeeshaKondisetty/ICP4/blob/main/Hover/hover.css)
***

## TASK-2-GitHub User Finder

In this task, we can fetch data from Github API using jQuery and map the response to display the required information.

**Approach:**

After entering the username, Ajax request is sent to the server in order to fetch the user details for the corresponding Username.

```
$.ajax({
        url: "https://api.github.com/users/" + user,
        type: 'GET',
        success: function (response, status, statusCode) {
            if (statusCode.status === 200) {
                showUser(response);
            } else {
                noSuchUser(user);
            }
        },
        error: function (response, status, statusCode) {
            noSuchUser(user);
        }
    })
```

When a user is found, we will fetch the values from the response and display.
```
    $("#heading").text(user.login);
    $("#userid").text(user.id);
    $("#proPic").attr("src", user.avatar_url);

    $('#proPic').click(function () {
        window.open($(this)[0].src, '_blank')
    });
    $('#repos').text(user.public_repos);
    const proLink = $("#proLink");
    proLink.text("Link to Profile");
    proLink.attr("href", user.html_url);
    $('#name').text(user.name);
```

Below is the screen where we need to enter the username we are looking for and click "Enter".

![](https://github.com/ManeeshaKondisetty/ICP4/blob/main/Hover/Wiki_Imgs/task2-1.png)

Now, enter the username you're looking for.

![](https://github.com/ManeeshaKondisetty/ICP4/blob/main/Hover/Wiki_Imgs/task2-2.png)

Now a request is sent to the API and it will fetch the details for the username.

![](https://github.com/ManeeshaKondisetty/ICP4/blob/main/Hover/Wiki_Imgs/task2-3.png)

When there is no user on that username, **Invalid Username** message will be displayed.

![](https://github.com/ManeeshaKondisetty/ICP4/blob/main/Hover/Wiki_Imgs/task2-4.png)

Source code: [JavaScript](https://github.com/ManeeshaKondisetty/ICP4/blob/main/GitHubUserFinder/jquery.js)

Source code: [HTML](https://github.com/ManeeshaKondisetty/ICP4/blob/main/GitHubUserFinder/index.html)

Source code: [CSS](https://github.com/ManeeshaKondisetty/ICP4/blob/main/GitHubUserFinder/style.css)

