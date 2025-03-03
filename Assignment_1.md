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

## Pushing the image to the docker hub

### command: docker login

![image](https://github.com/user-attachments/assets/87482afe-8ce0-4379-897a-cfaeda2acc4a)

###  command: docker tag 22it020-personal-api meghasreek25/22it020-personal-api:latest

![image](https://github.com/user-attachments/assets/2c396f29-fe5a-4309-8ef0-1be67a194bba)

### command: docker push  meghasreek25/22it020-personal-api:latest
![image](https://github.com/user-attachments/assets/a34f8beb-dc3b-490e-983e-639808c61030)

### search the pushed image--command:  docker search 22it020-personal-api

![image](https://github.com/user-attachments/assets/3692e1dd-b32f-4b1d-9464-77f29be1a50d)
![image](https://github.com/user-attachments/assets/64028791-7100-4597-b91d-9a3da6d2f5b4)


# 3 Get your friend's docker image and create a compose.yml and add the screenshots and commands here. Pls ensure that you tested the app correctly

