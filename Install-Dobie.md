This wiki is used to demonstrate Dobie (skills annotation) component installation and example usage.

### Docker Installation
1. Create Docker Network for Dobie

`sudo docker network create --subnet=172.18.0.0/24 dobie-network`

2. Build Dobie Image and run container

+ `sudo docker build -t qualichain/dobie:v1.1.0 .`
+ `sudo docker run --rm -it -p 9006:9006 --name dobie --net dobie-network --ip 172.18.0.22 qualichain/dobie:v1.1.0`

### Example Usage

```curl
curl --location --request POST 'http://localhost:9006/annotate' \
--header 'Content-Type: application/json' \
--data-raw '{
	"tasks" : [
		{
			"label" :"95671c903a5b97a9",
			"jobDescription" : "Moving Mobility Forward Aptiv is making mobility real. We are at the forefront of solving mobility toughest challenges. We have the people, experience, know-how and confidence to turn ideas into solutions. Solutions that move our world from what now to what next, while connecting us like never before. To us, nothing is impossible when you have the people with the passion to make anything possible. Mobility has the power to change the world, and we have the power to change mobility. Join our Innovative Team. Want to do more than just imagine the ways our world will move tomorrow? Here your opportunity. Join the technology company that is transforming the future of mobility today. About Aptiv Aptiv is a global technology company that develops safer, greener and more connected solutions, which enable the future of mobility."
}
]
}'
```