Object Creation in 5 Ways;
1. new operator
2. `EmpClass.class.newInstance()` - LoadClass using `Class.forname("EmpClass").newInstance()` -- using `newInstance()` of a `class
   forName()` - Classnot found Exception, newInstance - IllegalAccessException
3. `EmpClass.class.getConstructor().newInstance()` - unsing Constructor Class newInstance
4. Object cloning -  `Emp implements Clonable - @Override clone() { super.clone() }` - CloneNotSupportedException
5. Creating using DeSerialisation - Emp inplements Serialisable
```
   Serial- FileOutputSteam fos = new FOS("serial.txt"); - state storing to file fileNotfoundException
   ObjectOutputStream oos = new OOS(fos);
   oos.writeObject(new Emp());
   Deserial - FileInputStream fis = new FIS("serial.txt");
   ObjInputStream ois = OIS(fis);
   Emp emp = ois.readObject();
```