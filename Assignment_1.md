# 1 Commit the code in the respective files

## file name:personal-api.py

![image](https://github.com/user-attachments/assets/6d4b8f3f-a0ab-4f84-86e0-460fc6ece22f)

## Docker file creation: Dockerfile

![image](https://github.com/user-attachments/assets/1c862a9b-b49a-4ef9-b1d1-752910f1efbb)

# 2 Screenshots and commands that you used to build the docker image. Pls note the image name should be `Reg-Number-personal-api(Example: 1214214-personal-api)`

## Creating an docker image
### Command: docker build -t 22it020-personal-api .

![image](https://github.com/user-attachments/assets/21a13669-d2c2-4bd1-bed6-113a89aca314)

## Creating a docker container
### Command: docker run -d -p 5550:5000 22it020-personal-api

![image](https://github.com/user-attachments/assets/7ea0a6a8-a41b-4710-b65a-732650b51e54)

## Testing the container
### localhost:5550/name

![image](https://github.com/user-attachments/assets/7edd610f-3a3b-4bd9-917d-feb400659d38)

### localhost:5550/register_number

![image](https://github.com/user-attachments/assets/0bc414f9-42e1-434f-b4b1-e4fb6aaf41c9)

### localhost:5550/department

![image](https://github.com/user-attachments/assets/4bbb5851-1a03-45f0-a3e5-b2122260a12c)


# 3 Get your friend's docker image and create a compose.yml and add the screenshots and commands here. Pls ensure that you tested the app correctly

