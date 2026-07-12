# Ordenar-la-estructura-en-el-Explorador-de-Soluciones
Si tu proyecto "Arquitectura N-Capas" ya tiene carpetas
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


