Let's create a go server and exposed working directory over http using FileServer.
package main
import (
 "fmt"
 "log"
 "net/http"
 )
func main() {
fmt.Println("Hello,বাংলাদেশ")
 http.Handle("/", http.FileServer(http.Dir(".")))
 log.Printf("Starting httpweb Server on port 3005")
 log.Fatal(http.ListenAndServe(":3005", nil))
}
Now run the go server by following command >> "go run pi.go"
To test this go server visit http://<pi-ip>:3005/