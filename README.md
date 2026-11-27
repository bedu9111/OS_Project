# AWARE CPU Scheduling Simulator

An interactive React application for visualizing and comparing four uniprocessor CPU scheduling algorithms:

- SJF — Shortest Job First
- SRTF — Shortest Remaining Time First
- HRRN — Highest Response Ratio Next
- AWARE — a proposed selective-preemption scheduling algorithm

The simulator animates processes as they move from the incoming queue to the ready queue, CPU, and completed queue. It also highlights prolonged waiting and compares algorithm performance through Gantt charts and visual metrics.

## Live demo

[Open the deployed simulator](https://os-project-omega-three.vercel.app/)



## Features

- Clock-by-clock scheduling animation
- Play, pause, reset, step, and speed controls
- Incoming, ready, running, and completed process queues
- Live remaining-time and waiting-time values
- Configurable starvation-risk warning threshold
- Animated Gantt timeline
- Average waiting, turnaround, and response times
- Context-switch and maximum-wait comparison
- Donut charts, bar charts, and a detailed comparison table
- Editable arrival and burst times
- Adjustable AWARE preemption threshold
- Responsive desktop and mobile layout

## AWARE prototype

The current AWARE prototype starts from the process with the shortest remaining time but only preempts the running process when the improvement is large enough:

```text
R(current) - R(new) >= T
```

Here, `T` is a configurable preemption threshold. This selective-preemption rule is intended to avoid context switches that produce only a small remaining-time improvement.

> Note: The current prototype implements selective preemption. Waiting-time aging and an adaptive threshold are planned extensions and are not yet part of the scheduling decision.

## Default workload

| Process | Arrival time | Burst time |
| --- | ---: | ---: |
| P1 | 0 | 8 |
| P2 | 1 | 6 |
| P3 | 2 | 2 |
| P4 | 3 | 4 |
| P5 | 5 | 1 |

With an AWARE threshold of `2`, the default comparison is:

| Algorithm | Average waiting | Average turnaround | Context switches |
| --- | ---: | ---: | ---: |
| SJF | 6.40 | 10.60 | 4 |
| SRTF | 4.40 | 8.60 | 7 |
| HRRN | 6.60 | 10.80 | 4 |
| AWARE | 4.60 | 8.80 | 6 |

## Run locally

### Requirements

- Node.js 20.19 or newer
- npm

### Installation

```bash
git clone <your-repository-url>
cd aware-scheduler-simulator
npm install
npm run dev
```

Open the local address printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

The optimized site is generated in `dist/`.

## Project structure

```text
aware-scheduler-simulator/
├── .github/workflows/ci.yml  # GitHub build verification
├── .openai/hosting.json      # ChatGPT Sites deployment configuration
├── src/
│   ├── main.jsx              # Scheduling engines and React interface
│   └── styles.css            # Responsive visual design
├── index.html
├── package.json
└── package-lock.json
```

## Scheduling calculations

```text
Turnaround Time = Completion Time - Arrival Time
Waiting Time    = Turnaround Time - Burst Time
Response Time   = First Start Time - Arrival Time
HRRN Ratio      = (Waiting Time + Burst Time) / Burst Time
```

## Starvation-risk indicator

A finite simulation eventually completes every process, so it does not prove infinite starvation. The interface instead marks a process as **at risk** when its waiting time reaches the selected warning threshold. This demonstrates the prolonged-waiting condition that can become starvation when new short jobs continue to arrive.

## Future improvements

- Add waiting-time aging to the AWARE scheduling score
- Make the preemption threshold adaptive to ready-queue conditions
- Model nonzero context-switch overhead
- Add workload presets and result export
- Add automated unit tests for each scheduling engine

## Demo Link : https://os-project-omega-three.vercel.app/




class InvalidRentalPeriodException extends Exception {
    InvalidRentalPeriodException(String message) {
        super(message);
    }
}

class VehicleNotAvailableException extends Exception {
    VehicleNotAvailableException(String message) {
        super(message);
    }
}

abstract class Vehicle {
    private String id;
    private String model;
    private boolean rentStatus;

    Vehicle(String id, String model) {
        this.id = id;
        this.model = model;
        this.rentStatus = false;
    }

    public String getModel() {
        return model;
    }

    public boolean isRented() {
        return rentStatus;
    }

    public void setRentStatus(boolean status) {
        rentStatus = status;
    }

    abstract double requestRent(int days)
        throws InvalidRentalPeriodException,
               VehicleNotAvailableException;
}

class Car extends Vehicle {
    Car(String id, String model) {
        super(id, model);
    }

    @Override
    double requestRent(int days)
        throws InvalidRentalPeriodException,
               VehicleNotAvailableException {

        if (days <= 0)
            throw new InvalidRentalPeriodException(
                "Invalid rental period");

        if (isRented())
            throw new VehicleNotAvailableException(
                "Car is already rented");

        setRentStatus(true);
        return days * 1000;
    }
}

class Bike extends Vehicle {
    Bike(String id, String model) {
        super(id, model);
    }

    @Override
    double requestRent(int days)
        throws InvalidRentalPeriodException,
               VehicleNotAvailableException {

        if (days <= 0)
            throw new InvalidRentalPeriodException(
                "Invalid rental period");

        if (isRented())
            throw new VehicleNotAvailableException(
                "Bike is already rented");

        setRentStatus(true);
        return days * 300;
    }
}

public class VehicleRental {
    public static void main(String[] args) {

        Vehicle car = new Car("C101", "Toyota");
        Vehicle bike = new Bike("B101", "Honda");

        try {
            System.out.println("Car Rent: Rs. " 
                               + car.requestRent(3));

            System.out.println("Bike Rent: Rs. "
                               + bike.requestRent(2));

            car.requestRent(2);

        } catch (InvalidRentalPeriodException |
                 VehicleNotAvailableException e) {
            System.out.println(e.getMessage());
        }

        try {
            bike.requestRent(0);

        } catch (InvalidRentalPeriodException |
                 VehicleNotAvailableException e) {
            System.out.println(e.getMessage());
        }
    }
}







class Download extends Thread {
    private String fileName;

    Download(String fileName) {
        this.fileName = fileName;
    }

    @Override
    public void run() {
        try {
            for (int i = 0; i <= 100; i += 5) {

                System.out.println(fileName + " : " + i + "%");

                if (i < 100)
                    Thread.sleep(500);
            }

        } catch (InterruptedException e) {
            System.out.println(e.getMessage());
        }
    }
}

public class DownloadManager {
    public static void main(String[] args)
        throws InterruptedException {

        Download t1 = new Download("video.mp4");
        Download t2 = new Download("music.mp3");
        Download t3 = new Download("report.pdf");

        t1.start();
        t2.start();
        t3.start();

        t1.join();
        t2.join();
        t3.join();

        System.out.println("All downloads complete");
    }
}






import java.util.ArrayList;

class MyStack {
    ArrayList<Integer> stack = new ArrayList<>();

    void push(int value) {
        stack.add(value);
    }

    int pop() {
        if (isEmpty()) {
            System.out.println("Stack Underflow");
            return -1;
        }

        return stack.remove(stack.size() - 1);
    }

    int peek() {
        if (isEmpty())
            return -1;

        return stack.get(stack.size() - 1);
    }

    boolean isEmpty() {
        return stack.isEmpty();
    }

    void display() {
        System.out.println(stack);
    }
}

public class StackDemo {
    public static void main(String[] args) {

        MyStack s = new MyStack();

        s.push(10);
        s.push(20);
        s.push(30);

        System.out.print("Stack: ");
        s.display();

        System.out.println("Popped: " + s.pop());
        System.out.println("Top: " + s.peek());

        System.out.print("Updated Stack: ");
        s.display();

        System.out.println("Is Empty: " + s.isEmpty());
    }
}



import java.util.ArrayList;

class MyQueue {
    ArrayList<Integer> queue = new ArrayList<>();

    void enqueue(int value) {
        queue.add(value);
    }

    int dequeue() {
        if (isEmpty()) {
            System.out.println("Queue Underflow");
            return -1;
        }

        return queue.remove(0);
    }

    int peek() {
        if (isEmpty())
            return -1;

        return queue.get(0);
    }

    boolean isEmpty() {
        return queue.isEmpty();
    }

    void display() {
        System.out.println(queue);
    }
}

public class QueueDemo {
    public static void main(String[] args) {

        MyQueue q = new MyQueue();

        q.enqueue(10);
        q.enqueue(20);
        q.enqueue(30);

        System.out.print("Queue: ");
        q.display();

        System.out.println("Removed: " + q.dequeue());
        System.out.println("Front: " + q.peek());

        System.out.print("Updated Queue: ");
        q.display();

        System.out.println("Is Empty: " + q.isEmpty());
    }
}



import java.io.*;

public class FileCopy {
    public static void main(String[] args) {

        if (args.length != 2) {
            System.out.println(
                "Usage: java FileCopy source destination");
            return;
        }

        try (
            FileInputStream fis = new FileInputStream(args[0]);
            FileOutputStream fos = new FileOutputStream(args[1])
        ) {

            int data;

            while ((data = fis.read()) != -1) {
                fos.write(data);
            }

            System.out.println("File copied successfully.");

        } catch (IOException e) {
            System.out.println(e.getMessage());
        }
    }
}



import java.io.*;

class Student implements Serializable {

    private static final long serialVersionUID = 1L;

    int id;
    String name;
    double marks;

    Student(int id, String name, double marks) {
        this.id = id;
        this.name = name;
        this.marks = marks;
    }

    void display() {
        System.out.println("ID: " + id);
        System.out.println("Name: " + name);
        System.out.println("Marks: " + marks);
    }
}

public class SerializationDemo {
    public static void main(String[] args) {

        Student s1 = new Student(101, "Rahul", 85.5);

        // Serialization
        try (
            ObjectOutputStream out = new ObjectOutputStream(
                new FileOutputStream("student.ser"))
        ) {

            out.writeObject(s1);

            System.out.println("Object serialized successfully.");

        } catch (IOException e) {
            System.out.println(e.getMessage());
        }

        // Deserialization
        try (
            ObjectInputStream in = new ObjectInputStream(
                new FileInputStream("student.ser"))
        ) {

            Student s2 = (Student) in.readObject();

            System.out.println("Object deserialized successfully.");

            s2.display();

        } catch (IOException | ClassNotFoundException e) {
            System.out.println(e.getMessage());
        }
    }
}


import java.sql.*;
public class CRUD {
    public  static  void main( String[] args ) {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            Connection con = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/college",
                "root",
                "@mysql9841200245"
            );
            Statement st = con.createStatement();

            //Creating Table
            st.executeUpdate(
                "create table if not exists Student(" +
                "id int primary key ," +
                "name varchar(30)," +
                "marks double" +
                ")"
            );
            System.out.println("Table Created Successfully");

            //Inserting some records
            st.executeUpdate(
                "insert into Student values(101,'Hem',99)"
            );
            System.out.println("Records Inserted Successfully");

            //Reading Records
    
            ResultSet rs = st.executeQuery(
                "select * from Student"
            );
            System.out.println("Student Records");
            while( rs.next() ) {
                System.out.println(
                    rs.getInt("id") + " " + 
                    rs.getString("name") + " " +
                    rs.getDouble("marks") 
                );
            }
            rs.close();

            //Updating Records
            st.executeUpdate(
                "update Student set marks = 100 where id = 101"
            );
            System.out.println("Updated Records");
            rs = st.executeQuery(
                "select * from Student"
            );
            while (rs.next()) {
                System.out.println(
                    rs.getInt("id") + " " + 
                    rs.getString("name") + " " + 
                    rs.getDouble("marks")
                );
            }
            rs.close();

            //Deleting
            st.executeUpdate(
                "delete from Student where id = 101"
            );
            System.out.println("Record Deleted Successfully");

            st.close();
            con.close();

        }
        catch( Exception e ) {
            System.out.println("Error:" + e.getMessage() );
        }
    }
}
        




import java.awt.*;
import java.awt.event.*;

public class AWTDemo extends Frame
    implements ActionListener {

    TextField t1, t2;
    Button b;
    Label result;

    AWTDemo() {

        setTitle("Addition Calculator");
        setSize(350, 250);
        setLayout(new FlowLayout());

        add(new Label("First Number:"));
        t1 = new TextField(15);
        add(t1);

        add(new Label("Second Number:"));
        t2 = new TextField(15);
        add(t2);

        b = new Button("Add");
        add(b);

        result = new Label("Result:              ");
        add(result);

        b.addActionListener(this);

        addWindowListener(new WindowAdapter() {
            public void windowClosing(WindowEvent e) {
                dispose();
            }
        });

        setVisible(true);
    }

    public void actionPerformed(ActionEvent e) {

        try {
            int a = Integer.parseInt(t1.getText());
            int b = Integer.parseInt(t2.getText());

            result.setText("Result: " + (a + b));

        } catch (NumberFormatException ex) {
            result.setText("Invalid Input");
        }
    }

    public static void main(String[] args) {
        new AWTDemo();
    }
}



import java.awt.*;
import java.awt.event.*;

public class MouseDemo extends Frame
    implements MouseListener {

    Label l;

    MouseDemo() {

        setSize(400, 300);
        setTitle("Mouse Event");
        setLayout(new FlowLayout());

        l = new Label("Perform Mouse Action");
        add(l);

        addMouseListener(this);

        addWindowListener(new WindowAdapter() {
            public void windowClosing(WindowEvent e) {
                dispose();
            }
        });

        setVisible(true);
    }

    public void mouseClicked(MouseEvent e) {
        l.setText("Mouse Clicked");
    }

    public void mousePressed(MouseEvent e) {
        l.setText("Mouse Pressed");
    }

    public void mouseReleased(MouseEvent e) {
        l.setText("Mouse Released");
    }

    public void mouseEntered(MouseEvent e) {
        l.setText("Mouse Entered");
    }

    public void mouseExited(MouseEvent e) {
        l.setText("Mouse Exited");
    }

    public static void main(String[] args) {
        new MouseDemo();
    }
}




curl -L -o mysql-connector-j-9.3.0.jar https://repo.maven.apache.org/maven2/com/mysql/mysql-connector-j/9.3.0/mysql-connector-j-9.3.0.jar


ls *.jar

javac -cp "*" CRUDDemo.java

java -cp ".:*" CRUDDemo






