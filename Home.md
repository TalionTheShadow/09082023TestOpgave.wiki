´´´ using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.InteropServices;
using System.Security.Cryptography.X509Certificates;
using System.Text;
using System.Threading.Tasks;

// Meningen med et namespace er at kunne organisere relateret kode som fx classes, structs, interfaces, enums og det hjælper med navn konflikter. De er fundamentale i C#
namespace TestProgram
{
    internal class Program
    {
        // En class er en data structure som har data, functions, operators. Det er ligesom et blueprint.
        public class Name
        {
            // Dette er constructor, og den bruges til at initialisere dataen af et object. 
            private string _input;
            public Name(string input)
            {
                _input = input;
            }
            // Det her er en metode som returner length af input.
            public int Count () 
            { 
            // Hvis at return typen ikke er void, kan methoden return en value, og det stoppe execution af methoden. 
                return _input.Length;
            }
           static int Dcount ()
            {
                
            }
        }
        static void Main(string[] args)
            // Main er entry point til programmets kode.
        {
        }
    }
} ´´´
