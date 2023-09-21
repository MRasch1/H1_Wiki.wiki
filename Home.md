[1. Eleven kan anvende et objektorienteret programmeringssprog til at udarbejde konsolprogrammer, der indeholder flere klasser og er i overensstemmelse med OOP konceptet.](https://github.com/MRasch1/K-rselslog)



[2. Eleven har en grundlæggende viden om det valgte programmeringssprog/framework.](https://github.com/MRasch1/Tre-Cases)

 

3. Eleven kan definere og designe egne klasser.

 <details>

```c#

public class Fruit()
{

string fruit = "Banana";

}
```

</details>

4. Eleven kan erklære og instantiere objekter.

 <details>

```c#

class Fruit()
{

string fruit = "Banana";

static void Main(string[] args)
{
Fruit myObj = new Fruit();
Console.WriteLine(myObj.fruit);
}
}

```

</details>

[5. Eleven kan redegøre for typer af collections og kan udpege hensigtmæssigt i forhold til et behov.](https://github.com/MRasch1/OOP007_Praktisk-Opgave_Galactica/tree/master/OOP007_Praktisk-Opgave)

 

[6. Eleven kan anvende en given kodestandard for det pågældende sprog.](https://github.com/MRasch1/Person-objekt/blob/master/OOP001/Person.cs)

 

7. Eleven kan håndtere "exception handling".

<details>

```c#

try
{
string[] fruits ={"Banana", "Apple", "Pear"};
Console.WriteLine(fruits[5]);
}
catch (Exception e)
{
Console.WriteLine(e.Message);
//Or
//Console.WriteLine("Something went wrong");
}

```

</details>
 

[8. Eleven kan redegøre for OOP konceptet såsom indkapsling, polymorfi og arv.](https://github.com/MRasch1/Person-objekt/blob/master/OOP001/Person.cs)

 

[9. Eleven kan udarbejde en applikation som gør brug af OOP konceptet.](https://github.com/MRasch1/Containerskib_Opgave/tree/master/Containerskib_Opgave)

 

10. Eleven kan implementere abstrakte klasser og metoder.

<details>

```c#

abstract class Fruits
{
public abstract void fruitColor();
}

class Banana : Fruits
{

public override void fruitColor()
{
Console.WriteLine("Banana is yellow");
}

}

```

</details>
 

11. Eleven kan skelne mellem override og overload af metoder.

<details>

Method override: Tillader dig at bruge den samme metode men med andre input parameter.

Method overload: Er en del af polymorphism, som gør brug af arv. Du kan bruge en metode fra parent klassen i flere forskellige child klasser
og på den måde have den samme klasse gøre noget forskelligt i klasserne som har nedarvet metoden.

</details>

 

12. Eleven kan skelne mellem valget af "access modifiers"/virkefelter.

<details>

Public: koden er tilgængelig i alle klasser.
Private: koden er kun tilgængelig i den klasse den er lavet indenfor.
Protected: koden er tilgængelig indenfor dens egen klasse, eller fra en nedarvet klasse.

</details>