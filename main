// 10.11.2025...
//to-do add, delete, finish, exit app...
import Foundation
class main{
    func manage(){
        print("""
            TO - DO - LIST 
        1=Add | 2=Finish | 3=Show | 4=Exit
        ____________________________________
        """)
        var tasks : [Task] = []
        while true{
            print("enter your choice...")
            // let choice = Int(readLine()!)!
            var choice: Int
            if let input = readLine(){
                choice = Int(input)!
            }else{
                choice = 44
            }
            switch choice{
                case 1:        //adding tasks...
                    print("enter tasks to be added, d for done...")
                    let task = readLine()!
                    while task != "d"{
                        let t = Task()
                        t.name = task
                        t.done = true
                        tasks.append(t)
                    }
                case 2:        //finishing tasks...
                    print("enter task no. to be finished...")
                case 3:        //show tasks...
                    for t in tasks{
                        print(t.name)
                    }
                case 4:        //exiting app...
                    exit(0)
                default:
                    print("invalid choice")
            }
        }
        print("test")
    } 
}
let obj = main()
obj.manage()
