## Fluxograma de funcionamento
![List4Me-Flowchart](https://user-images.githubusercontent.com/84297648/160259562-d6be8e1e-5697-4420-9f3b-f78699cb8f02.png)

## Formatação de structs

### Struct Task 
```swift
struct Task: Codable {
    let done: Bool
    let deadline: String
    let title: String
    let id: Int
    let category: String
    let createdAt: String
}
```

### Struct Activity
```swift
struct Activity: Codable {
    var context: String
    var tasks: [Task]
}
```

## Modelagem do JSON
```swift
[
  {
    "context" : String(),
    "activities" : [
      {
        "category" : String(),
        "title" : String(),
        "done" : Bool(),
        "createdAt" : String(),
        "id" : Int(),
        "deadline" : String(),
      }
    ]
  }
]
```
