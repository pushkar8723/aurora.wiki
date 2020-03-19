The docker images are generated for each module is automatically published on Github packages. And as Github packages require auth for even for public repositories, there are certain steps that need to be done to pull these images.

### Generate Personal Access Tokens

- Go to [Personal Access Token Page](https://github.com/settings/profile) and click on the `Generate New Token` button.

    > <img width="403" alt="Screenshot 2020-03-19 at 9 45 31 PM" src="https://user-images.githubusercontent.com/2996493/77088788-fa603080-6a2a-11ea-80b0-71cd005d8db6.png">

- Enter token name in `Note` field and select `repo`, `write:packages` and `read:packages` scope.

    > <img width="785" alt="Generate Personal Access Tokens" src="https://user-images.githubusercontent.com/2996493/77088417-6e4e0900-6a2a-11ea-9d68-9fc7314f751b.png">
- Save the generated token as it won't be shown again once you navigate away from the page

    > <img width="784" alt="Screenshot 2020-03-19 at 9 37 36 PM" src="https://user-images.githubusercontent.com/2996493/77088948-2c719280-6a2b-11ea-8ecb-ab0718043c6e.png">

### Login to Docker using this token

- Login to docker using command `docker login docker.pkg.github.com`
- Enter your github handle in Username.
- And enter your access token in Password.
    > ![docker login](https://user-images.githubusercontent.com/2996493/77090777-a3a82600-6a2d-11ea-9749-8ff8d53974cc.png)

You should get a `Login Succeeded` message and now you are all set to pull docker images from github packages.