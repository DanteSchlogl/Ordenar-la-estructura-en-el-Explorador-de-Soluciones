# Ordenar-la-estructura-en-el-Explorador-de-Soluciones
Si tu proyecto "Arquitectura N-Capas" ya tiene carpetas


Basándonos exactamente en los diagramas de tu material de estudio, el problema a resolver es integrar un MotorEléctrico (que tiene una interfaz totalmente distinta) a un sistema que ya funciona con la clase base Motor.  Aquí tenés el código estructurado para copiar, pegar y estudiar.1. El Sistema Viejo (Lo que no se puede tocar)Esta es la interfaz objetivo (Target) que usa tu cliente actualmente.  C#using System;

namespace Patrones.Adapter
{
    // Target: La clase abstracta que el sistema viejo ya conoce y usa
    public abstract class Motor
    {
        public abstract void Arrancar();
        public abstract void Acelerar();
        public abstract void Apagar();
        public abstract void CargarCombustible();
    }

    // Una implementación clásica que ya existe en el sistema
    public class MotorNaftero : Motor
    {
        public override void Arrancar() => Console.WriteLine("Motor naftero: Arrancando...");
        public override void Acelerar() => Console.WriteLine("Motor naftero: Acelerando...");
        public override void Apagar() => Console.WriteLine("Motor naftero: Apagando...");
        public override void CargarCombustible() => Console.WriteLine("Motor naftero: Cargando nafta...");
    }
}
2. El Sistema Nuevo (El "Adaptee" o Incompatible)Compraron este motor nuevo, pero sus métodos no coinciden con los que espera nuestro sistema.  C#using System;

namespace Patrones.Adapter
{
    // Adaptee: La clase nueva con una interfaz incompatible
    public class MotorElectrico
    {
        public void Conectar() => Console.WriteLine("Motor eléctrico: Batería conectada.");
        public void Activar() => Console.WriteLine("Motor eléctrico: Sistema activado.");
        public void Mover() => Console.WriteLine("Motor eléctrico: Moviendo vehículo.");
        public void Parar() => Console.WriteLine("Motor eléctrico: Vehículo detenido.");
        public void Desconectar() => Console.WriteLine("Motor eléctrico: Batería desconectada.");
        public void Enchufar() => Console.WriteLine("Motor eléctrico: Enchufado para recargar.");
    }
}
3. La Solución (El Adaptador)Aquí es donde ocurre la magia. Creamos una clase que el sistema viejo entienda (hereda de Motor), pero que por dentro traduzca las órdenes al sistema nuevo.  C#namespace Patrones.Adapter
{
    // Adapter: Traduce la interfaz vieja a la nueva
    public class ElectricoAdapter : Motor
    {
        // El adaptador está compuesto por el "Adaptee" (tiene una instancia adentro)
        private MotorElectrico _motorElectrico = new MotorElectrico();

        // Traducimos cada método viejo a su equivalente nuevo
        public override void Arrancar()
        {
            _motorElectrico.Conectar();
            _motorElectrico.Activar();
        }

        public override void Acelerar()
        {
            _motorElectrico.Mover();
        }

        public override void Apagar()
        {
            _motorElectrico.Parar();
            _motorElectrico.Desconectar();
        }

        public override void CargarCombustible()
        {
            _motorElectrico.Enchufar();
        }
    }
}
4. El Cliente (Prueba en Consola)Así es como el cliente usa el código sin enterarse de que el motor eléctrico funciona distinto por detrás.C#using System;

namespace Patrones.Adapter
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("--- PRUEBA MOTOR NAFTERO ---");
            Motor motorViejo = new MotorNaftero();
            UsarMotor(motorViejo);

            Console.WriteLine("\n--- PRUEBA MOTOR ELÉCTRICO (CON ADAPTADOR) ---");
            // El cliente usa el adaptador pensando que es un motor normal
            Motor motorNuevo = new ElectricoAdapter(); 
            UsarMotor(motorNuevo);

            Console.ReadKey();
        }

        // El cliente está programado contra la interfaz Target (Motor)
        static void UsarMotor(Motor motor)
        {
            motor.CargarCombustible();
            motor.Arrancar();
            motor.Acelerar();
            motor.Apagar();
        }
    }
}












ORDENAR: 

1. Ordenar la estructura en el Explorador de SolucionesSi tu proyecto "Arquitectura N-Capas" ya tiene carpetas, vamos a ubicar las clases del patrón Adapter allí:En la carpeta Domain: Creá un nuevo archivo llamado Motor.cs y pegá el código de la clase abstracta Motor y la clase MotorNaftero.  En la carpeta DAL: Creá un nuevo archivo llamado MotorElectrico.cs y pegá allí la lógica del motor nuevo (el Adaptee).  En la carpeta BLL: Creá un archivo llamado ElectricoAdapter.cs. Aquí es donde va la lógica que une ambos mundos.  En Form1.cs (UI): Vamos a hacer que el botón que ya tenías cree una instancia del adaptador y la pruebe.2. Implementación paso a pasoPaso A: Definir el "Target" (Domain)Copiá esto en Domain/Motor.cs:



2. Implementación paso a paso
Paso A: Definir el "Target" (Domain)
Copiá esto en Domain/Motor.cs:

namespace Arquitectura_N_Capas.Domain
{
    public abstract class Motor {
        public abstract void Arrancar();
        public abstract void Acelerar();
        public abstract void Apagar();
    }

    public class MotorNaftero : Motor {
        public override void Arrancar() => System.Windows.Forms.MessageBox.Show("Motor Naftero: Arrancando");
        public override void Acelerar() => System.Windows.Forms.MessageBox.Show("Motor Naftero: Acelerando");
        public override void Apagar() => System.Windows.Forms.MessageBox.Show("Motor Naftero: Apagando");
    }
}






Paso C: El Adaptador (BLL)
Copiá esto en BLL/ElectricoAdapter.cs:


using Arquitectura_N_Capas.Domain;
using Arquitectura_N_Capas.DAL;

namespace Arquitectura_N_Capas.BLL
{
    public class ElectricoAdapter : Motor
    {
        private MotorElectrico _motorElectrico = new MotorElectrico();

        public override void Arrancar() {
            _motorElectrico.Conectar();
            _motorElectrico.Activar();
        }
        public override void Acelerar() => _motorElectrico.Mover();
        public override void Apagar() => _motorElectrico.Parar();
    }
}




3. Ejecución en la UI
Ahora, en tu Form1.cs, podés agregar un botón nuevo que pruebe el adaptador. El profesor verá que la UI trata al motor eléctrico como si fuera un motor común:



private void btnProbarMotor_Click(object sender, EventArgs e)
{
    // El cliente solo conoce la clase abstracta 'Motor'
    Motor miMotor = new ElectricoAdapter(); 
    
    // El cliente ejecuta los métodos estándar sin saber que son eléctricos
    miMotor.Arrancar();
    miMotor.Acelerar();
    miMotor.Apagar();
}


¿Por qué esto aprueba?Separación de responsabilidades: La UI nunca sabe que existe un MotorElectrico, solo conoce la interfaz Motor.  Cumplimiento del Patrón: Estás usando la composición dentro del adaptador para delegar las tareas al objeto incompatible.  Mantenimiento: Si mañana aparece un "Motor Híbrido", solo creás un HíbridoAdapter y el resto de tu sistema queda intacto.  ¿Pudiste crear los archivos? Si te da error de nombres, acordate de revisar que el namespace al principio de cada archivo coincida con la carpeta donde lo pusiste.

 RE CREARLO
  
  Paso 1: Estructura de Carpetas
En tu proyecto, hacé clic derecho en la solución -> Agregar -> Nueva Carpeta y crea estas 4:

Domain (Entidades)

DAL (Acceso a datos)

BLL (Lógica de negocio/Patrones)

UI (Tus formularios)

Paso 2: El código de las Capas
1. Capa Domain (Domain/Motor.cs)
Aquí definimos el "Target" (la interfaz estándar).

C#
namespace Arquitectura_N_Capas.Domain
{
    public abstract class Motor {
        public abstract void Arrancar();
        public abstract void Acelerar();
    }
}
2. Capa DAL (DAL/MotorElectrico.cs)
Aquí está la clase incompatible (el "Adaptee") que no sigue las reglas de Motor.

C#
namespace Arquitectura_N_Capas.DAL
{
    public class MotorElectrico {
        public void Conectar() => System.Windows.Forms.MessageBox.Show("Eléctrico: Conectado");
        public void Activar() => System.Windows.Forms.MessageBox.Show("Eléctrico: Activado");
        public void Mover() => System.Windows.Forms.MessageBox.Show("Eléctrico: Moviendo");
    }
}
3. Capa BLL (BLL/ElectricoAdapter.cs)
Aquí hacemos la magia del patrón: implementamos Motor pero usamos a MotorElectrico dentro.

C#
using Arquitectura_N_Capas.Domain;
using Arquitectura_N_Capas.DAL;

namespace Arquitectura_N_Capas.BLL
{
    public class ElectricoAdapter : Motor
    {
        private MotorElectrico _motorElectrico = new MotorElectrico();

        public override void Arrancar() {
            _motorElectrico.Conectar();
            _motorElectrico.Activar();
        }
        public override void Acelerar() => _motorElectrico.Mover();
    }
}
4. Capa UI (Form1.cs)
Es el formulario donde probamos que todo funciona.

C#
using Arquitectura_N_Capas.Domain;
using Arquitectura_N_Capas.BLL;

private void btnEjecutar_Click(object sender, EventArgs e)
{
    // El cliente (UI) solo conoce a Motor (Target)
    // El adaptador hace que MotorElectrico se comporte como un Motor
    Motor miMotor = new ElectricoAdapter(); 
    
    miMotor.Arrancar();
    miMotor.Acelerar();
}
