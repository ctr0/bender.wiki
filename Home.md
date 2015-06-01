### **Bender**
**Bender** is a framework to apply the visitor design pattern to abstract source entities.  
The default project contains the source for Java beans.

To apply the visitor design pattern you only need to write a visitor class for the desired abstract source.

#### **Bender Beans**
For the following Java bean:

    public class Person {

        private String name;
        private int age;
        private List<Person> parents;

        public String getName() {
            return name;
        }
        public int getAge() {
            return age;
        }
    }

You can write a visitor like:

    public class PersonVisitor {

        @Bender("this")
        public void visitPerson(@Bender("name") String name, @Bender("this.age") int age) {
            // Do something...
        }

    }
#### **Bender XML**