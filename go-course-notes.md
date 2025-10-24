Loops

there is no while use a counter for counter< 3 { counter++ } infinite loop for { ... break; }

00:05
Functions

simulate enums ishhhhh -> https://go.dev/wiki/Iota

00:12
Slices

arrays are more memory efficient if you know you data could grow use slides: slides -> "dynamic arrays" an slide could be a portion of an array or could be the entire array allNumbers:=numbers[:] allNumbers:=numbers[0:3] fruits := []string{"apple","banana","strawberry"} fruits.append(fruits, "kiwi")

00:13
Functions

functions: // There is no public predeccesor. To make the function public, you have to capitalize it. // func nameFunc (argument1 type1,argument2 type2) typeReturn { } func add -> is not exportable func Add -> is exportable multiple results func calculateSumAndProduct(a,b int) (int,int){ return a+b,a\*b } sum,product := calculateSumAndProduct(10,10)

00:00
CreateWorkout Handler

workout store go HandleCreateWorkout () NewWorkouthandler workout store, is an interface which decouples database connection . The interface allows decoupling the API layer from the specific database implementation, enabling easier database swapping and maintaining flexibility across application layers w.Header().Set("Content-Type", .... json.NewEnconder(w),Enconde(createdWorkout) in app.go was missing the workoutStore:= storeNewPostgresWorkoutstore(pgDB) workoutHandler := api.newWorkoutHandler(workoutStore)

04:02
Variables & Basic Types

age := 27 // declare and make the compiler infer the type for us -> variable := value formating when save: https://pkg.go.dev/cmd/gofmt // zero values ~ default values int - float0.0 - string "" bool false

04:46
Writing Your First main.go

go run main.go go build -o main main.go -> making a binary file

05:43
Arrays

arrays numbers :=[5]int{10,20,30,40,50} compiler expect 5 spaces on the array (have a capacity of 5) matriz matrix :=[2][3]int{ {1,2,3}, {4,5,6} }

00:11
Pointers & Struct Methods

siempre se envian copias de los valores cuando se pasan por funciones entonces no cambia el objeto origianl si dentro de la funcion cambia el valor ahora pointers: con el _ en el parametro de la function y para enviarlo usar & cuando se usan los pointers, si pasamos el objeto (es decir por referencia -> estmaos enviando la direccion de memoria de esa variable, asi que si cambia el valor, el valor del objeto original si cambia (To create a pointer to a variable, use the ampersand (&) symbol before the variable name, which returns the memory address of the variable. To dereference and modify the value, use the asterisk (_) symbol before the pointer variable.)

00:51
Maps

maps -> are hashmaps capitalCities := map[string]string{ "USA": "Washington D.C", } capital, exist := capitalCiries["Germany"] if exist { } else{ } delete(capitalCities, "Germany")

01:14
Role-Playing Game Exercise

// modifyPersonName is now a method on my person struct type : func (person *Person) modifyPersonName { } func (person *Person) ModifyPersonAge { } (Methods and fields starting with a capital letter are exported and can be accessed from other packages. Methods and fields starting with a lowercase letter are only accessible within the same package.) When should you consider using pointers instead of passing values in Go? Consider using pointers when you want to modify the original value across multiple functions, avoid copying large structs, or when you need to persist changes outside a function's scope. A good rule of thumb is to use pointers when passing structs through multiple functions repeatedly. When appending items to a slice in Go, how does memory allocation work? Go reuses the underlying array's length and capacity when appending, replacing values without necessarily creating an entirely new data structure, which helps maintain memory efficiency

01:52
Structs

structs data type can hold data and pass around along the app. versatility //Person is a type and struct at the same type (custom data type type Person struct { Name string Age int } func main () { person := Person {Name: "JoHN", Age: 25} fmt.Printf("This is oyt persons %+v\n", person } //the + is added to add the property names } anonimous struct (test purposes ) employee := struct { name string id int }{ name: "alice", id: 123 } IN GO , AVLUES ARE PASSED BY VALUE. UNLESS IT IS EXPLICITELY SAID SO nested structs type Address struct { Street stirng City stirng } type Contact struct { Name string Address Address Phone string } contact :=Contact { Name: "Marc", Address: Address { Street: "123..." }, } we can omit values because of the default values

10:57
Creating the Go Project

go mod init github.com/YOUR_USER_NAME/femProject //go.mod ~ equivalent to package.json for js web dev touch main.go package main func main() { } keep the main go as slim and simple as you can https://go.dev/doc/modules/layout // folders in go -> packages internal/ app /app.go: how to handle data ask yourself if you need a struct. Does this package need a struct. /internal/routes/routes.go to import the intenal packages within you project you should import it by using: import("<go.mod module>/package") panic = self destruction. wipe and close app.

00:01
Creating an HTTP Server

declare server server := &http.Server{ Addr: "8080", //port IdleTimeout: time.Minute, // max amount to wait for the next request when keep-alives are enabled ReadTimeout: 10*time.Second, // max duration for reading the entire request including the body WriteTimeout: 30 * time.Second, } err = server.ListenAndServe() if err != nil app.Logger.Fatal(err) http handler : func HealthCheck(w http.ResponseWriter, r \*http.Request) in main func .... http.HandleFunc("/health", HealthCheck) //2 argumtens : the path of where this function is, and what the function is itself // functions are firstclass citizens meaning you can pass them as variables

01:45
Chi Router

func (a *Application) HealthCheck( ....) -> means that our application struct has now a method called HealthCheck to reference it we can use Chi package (go-chi) https://github.com/go-chi/chi to handle routers (is so close to the standar go get -u github.com/go-chi/chi/v5 modifies the request pointer from our methods and allows us to inject things and retrieve things from the request to insert our own middleware it creates a go.sum (package-lock.json similar) routes.go: func SetupRoutes(app *app.Application) \*chi.Mux. ...... add the SetupRoutes on main.go and add it as a Handler

01:54
Getting Workouts By ID

https://github.com/Melkeydev/fem-project-live/blob/main/post_notes.txt The current code can be found on the 1.5 + post notes commitx https://github.com/Melkeydev/fem-project-live/commit/906b53e39aa4d99507a0fb0e8005f22966746694 The SQL query can be copied from the repo https://github.com/Melkeydev/fem-project-live/blob/main/internal/store/workout_store.go#L85 queryRow (query, ...). Scan(pointers...) The SQL query can be copied from the repo https://github.com/Melkeydev/fem-project-live/blob/main/internal/store/workout_store.go#L99

02:03
Postgres Database Docker Container

https://github.com/Melkeydev/fem-project-live postgresql driver: https://github.com/jackc/pgx go get github.com/jackc/pgx/v4/stdlib https://pkg.go.dev/fmt Add enhanced configuration to the connection pool settings with: db.SetMaxOpenConns(), db.SetMaxIdleConns(), and db.SetConnMaxIdleTime() database layer a store package was created to talk to the postgress then in the appgo we instatiate it with store.Open() and in Application struct we added DB \*sql.DB in main.go we can add defer app.DB.Close() -> that means that at the very end of execution, after everything else has been done, then go and call this function

02:12
pgx Driver for PostgreSQL

connect to DB using a driver: pgx (go get github.com/jackc/pgx/v4/stdlib) in the store folder create a file: database.go host=localhost user=postgres password=postgres dbname=postgres port=5432 sslmode=disable It's a good idea to call db.Ping() to ensure the DSN is valid and the server is reachable Add enhanced configuration to the connection pool settings with: db.SetMaxOpenConns(), db.SetMaxIdleConns(), and db.SetConnMaxIdleTime()

02:28
SQL Migrations with Goose

using goose for DB migrations (https://github.com/pressly/goose) to modify schemas to use it, we shpould install it (go install github.com/pressly/goose/v3/cmd/goose@latest go get github.com/pressly/goose/v3/cmd/goose@latest) goose -version If you are troubleshooting, check if Goose is installed: ls -l ~/go/bin | grep goose export PATH=$HOME/go/bin:$PATH migrations folder -> fs.go The prefix 00001* is to ensure order of the migration files. Some prefer date/time prefixes like YYYYMMDDHHMM* repo: https://github.com/Melkeydev/fem-project-live/blob/main/migrations/00001_users.sql

04:22
Parsing Command-Line Flags

packages flag -> allows us to parse flags to be passed in when calling out function os

05:04
Defining Data Types in Store

json tag (struct tag) help us with the encoding and decoding json into struct reps a pointer because we want to know if it is null or not To explicitly allow checking for nil values, which provides more flexibility in handling optional or potentially unset numeric fields. decoupling DB we are going to interact with interfaces ( a collection of methods signatures)

07:30
Running Goose Migrations

psql -U postgres -h localhost -p 5432

10:31
CreateWorkout Query

https://frontendmasters.com/courses/sql/transactions/ ACID stands for Atomicity, Consistency, Isolation, and Durability quer := 'INSERT .... VALUES ($1, $2 ...)' tx.QueryRow( query, ...params para los $x ). Scan( ID) tx.Commit()

11:38
Updating Workouts

update:The SQL query can be copied from the repo https://github.com/Melkeydev/fem-project-live/blob/main/internal/store/workout_store.go#L141 tx.Exec(query, params...)

15:51
Handlers for Getting & Updating Workouts

What is the purpose of creating a pointer-based struct for update workout requests? To allow checking if values are truly nil or intended to be empty, which helps distinguish between intentional updates and zero values. This enables more precise server-side validation by differentiating between unset fields and explicitly empty fields Why are pointer types used for Title, Description, DurationMinutes, and CaloriesBurned in the update request struct? Because pointer types have a nil zero value, which allows distinguishing between unset fields and fields with zero/empty values.This provides more confidence in processing client requests by enabling precise field update checks What is the purpose of using json tags in the UpdateWorkoutRequest struct? JSON tags define how struct fields are mapped during JSON decoding, allowing the fields to match the expected JSON keys from the client request.This ensures that JSON data is correctly parsed into the struct fields during the update process
