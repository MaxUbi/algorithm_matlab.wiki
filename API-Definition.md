### /get/diagnostic_data/

**parameters:**

```js
{
	fromDate:"Date Object",
	toDate:"Date Object",
	userId:'String'
}
```

**response:**

```js
{
	scores:[{
		date:"Date Object",  // By day
		score:["Number"]  // Scores during a single day
	}]
}
```


### /post/kinect_data

**parameters:**

```js
{
	userId:"string",
	points:{
		$part:{
			x:"number",
			y:"number",
			z:"number"
		}
	}
}

$part is in 

- head
- shoulder
- shoulder_left
- shoulder_right
- elbow_left
- elbow_right
- spine
- hip_center
- hip_left
- hip_right
```

**results:**