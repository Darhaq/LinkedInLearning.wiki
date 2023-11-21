Program.cs
```csharp
using oop_adventure1.Src;

Console.WriteLine("Hello, what is your name?");

var name = Console.ReadLine();

if (name == String.Empty)
    name = "No Name";

var player = new Player(name);

Console.WriteLine("Welcome {0} to your OOP Adventure!", player.Name);
```

Character.cs
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
//Et namespace giver dig mulighed for at undgå navnekonflikter med klasserne i dit program.
namespace oop_adventure1.Src;

// public - Dette fortæller compileren, at den vil være tilgængelig for alle andre klasser i vores program.

/* abstract - Man bruger abstract for at fortælle de udviklere, der bruger din kode, og compileren,
at dette ikke er en klasse, der faktisk kan instantieres.
Den vil være en basisklasse, som andre klasser vil udvide fra for at få deres logik...
*/

public abstract class Character //Nu har vi vores første klasse, Character, men den gør ikke rigtig noget.
{
    public string Name { get; set; } /*Dette er en property, 
    og vi markerer det med et get set-nøgleord, som automatisk vil få compileren til at generere den kode, der skal til for at få denne name getter og setter til at fungere.
    */

    //så det, vi skal gøre, er at tilføje en constructor
    //Constructoren er det, der kaldes, når klassen oprettes
    //Du kan sætte al den kode, du vil, ind i en constructor for at konfigurere klassen, når den er initialiseret
    public Character(string name) //For at gøre dette, opretter vi en public contructor, og vi indsender et argument for character's name
    {
        //Dernæst vil vi tildele dette til en variabel
        Name = name; //I C# bruger vi store bogstaver til at definere navnet på et public field eller en property
    }
}
```