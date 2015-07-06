config.js is a JSON-based configuration file that controls the webserver.

`{
	"service" : {
		"api" : "http",
		"port" : 8080,
		"ip" : "192.168.1.105"
	},
	"http" : {
		"script" : "/hello"
	}
}`

The only part that you will need to change is the `"ip" : "xx.yy.z.aa"` section.

Use `ifconfig` to find your computer's local network address and enter it into the place in the JSON.

**Cornball will fail to execute without this correctly set.**  You will have to change this setting when your IP address changes.