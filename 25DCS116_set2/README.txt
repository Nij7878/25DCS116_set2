RESTAURANT BILLING COUNTERS - CEUE203

Project structure:
src/
  kitchen/
    model/
      Menu.java
      ItemUnavailableException.java
      DaySales.java
      Counter.java
      DineInCounter.java
      OnlineCounter.java
    app/
      Main.java

Compile from the RestaurantBilling folder:

Windows:
  javac -d out src\kitchen\model\*.java src\kitchen\app\Main.java
  java -cp out kitchen.app.Main

macOS/Linux:
  javac -d out src/kitchen/model/*.java src/kitchen/app/Main.java
  java -cp out kitchen.app.Main

Expected final summary:
Dine-in: 3 bill(s), 1 rejected, Rs. 760
Online: 3 bill(s), 1 rejected, Rs. 820
Total bills: 6
Rejected: 2
Day total: Rs. 1580

The bill-line order can vary because the two counters run concurrently.
