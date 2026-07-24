# 📘 Codigo del proyecto final 
```c
#include <stdio.h>
#include <string.h>

#define MAX 100

//====================================================
// VARIABLES GLOBALES
// Se usan arreglos paralelos: la posicion "i" en cada
// arreglo corresponde siempre al mismo paciente.
//====================================================

char nombre[MAX][100];
int edad[MAX];
int dolor[MAX];
float temperatura[MAX];
int frecuenciaCardiaca[MAX];
int presion[MAX];
char respiracion[MAX];

int puntaje[MAX];
char prioridad[MAX][15];

int atendido[MAX];      // 0 = en espera, 1 = atendido
int totalPacientes = 0;


//====================================================
// PROTOTIPOS
//====================================================

// ---------- LECTURA SEGURA ----------
void limpiarBuffer();
int leerEnteroRango(char mensaje[], int min, int max);
float leerFloatRango(char mensaje[], float min, float max);
char leerRespiracion();

// ---------- MODULO 1: REGISTRO ----------
void registrarPaciente();
void mostrarPacientes();
void buscarPaciente();
void editarPaciente();
void eliminarPaciente();
void mostrarDatosPaciente(int i);

// ---------- MODULO 2: TRIAJE ----------
void calcularTriaje();
void ordenarCola();
void mostrarCola();
void intercambiar(int a, int b);

// ---------- MODULO 3: ATENCION Y REPORTES ----------
void atenderPaciente();
void mostrarEstadisticas();


//====================================================
// MAIN
// Solo muestra el menu y llama a las funciones.
//====================================================

int main(){

    int opcion;

    do{

        printf("\n=====================================\n");
        printf(" SISTEMA DE TRIAJE HOSPITALARIO\n");
        printf("=====================================\n");

        printf("1. Registrar paciente\n");
        printf("2. Mostrar pacientes\n");
        printf("3. Buscar paciente\n");
        printf("4. Editar paciente\n");
        printf("5. Eliminar paciente\n");
        printf("6. Calcular Triaje\n");
        printf("7. Mostrar Cola de Atencion\n");
        printf("8. Atender Paciente\n");
        printf("9. Mostrar Estadisticas\n");
        printf("10. Salir\n");

        opcion=leerEnteroRango("\nSeleccione una opcion: ",1,10);

        switch(opcion){
            case 1: registrarPaciente(); break;
            case 2: mostrarPacientes(); break;
            case 3: buscarPaciente(); break;
            case 4: editarPaciente(); break;
            case 5: eliminarPaciente(); break;
            case 6: calcularTriaje(); break;
            case 7: mostrarCola(); break;
            case 8: atenderPaciente(); break;
            case 9: mostrarEstadisticas(); break;
            case 10: printf("\nPrograma finalizado.\n"); break;
        }

    }while(opcion!=10);

    return 0;
}


//====================================================
// FUNCIONES DE LECTURA SEGURA
// Evitan que el programa se cierre o quede en un
// bucle infinito si el usuario escribe texto donde
// se espera un numero, y validan rangos permitidos.
//====================================================

//======================================
// FUNCION limpiarBuffer()
// Limpia el resto de la linea del
// teclado despues de leer un dato.
//======================================
void limpiarBuffer(){
    int c;
    while((c=getchar())!='\n' && c!=EOF);
}

//======================================
// FUNCION leerEnteroRango()
// Pide un numero entero, valida que
// sea numero y que este entre min y
// max. Se usa para edad, dolor,
// frecuencia, presion, menu, etc.
//======================================
int leerEnteroRango(char mensaje[], int min, int max){

    int valor, valido;

    do{
        printf("%s",mensaje);
        valido=scanf("%d",&valor);
        limpiarBuffer();

        if(valido!=1)
            printf("Entrada invalida. Ingrese un numero.\n");
        else if(valor<min || valor>max)
            printf("El valor debe estar entre %d y %d.\n",min,max);

    }while(valido!=1 || valor<min || valor>max);

    return valor;

}

//======================================
// FUNCION leerFloatRango()
// Igual que leerEnteroRango() pero
// para numeros decimales (temperatura).
//======================================
float leerFloatRango(char mensaje[], float min, float max){

    float valor;
    int valido;

    do{
        printf("%s",mensaje);
        valido=scanf("%f",&valor);
        limpiarBuffer();

        if(valido!=1)
            printf("Entrada invalida. Ingrese un numero.\n");
        else if(valor<min || valor>max)
            printf("El valor debe estar entre %.1f y %.1f.\n",min,max);

    }while(valido!=1 || valor<min || valor>max);

    return valor;

}

//======================================
// FUNCION leerRespiracion()
// Pide S o N y valida la respuesta.
//======================================
char leerRespiracion(){

    char valor;

    do{
        printf("Tiene dificultad respiratoria? (S/N): ");
        scanf(" %c",&valor);
        limpiarBuffer();

        if(valor!='S' && valor!='s' && valor!='N' && valor!='n')
            printf("Respuesta invalida. Ingrese S o N.\n");

    }while(valor!='S' && valor!='s' && valor!='N' && valor!='n');

    return valor;

}


//====================================================
// MODULO 1: REGISTRO
//====================================================

//======================================
// FUNCION registrarPaciente()
// Pide los datos de un nuevo paciente,
// valida los datos basicos y lo guarda
// en los arreglos paralelos.
//======================================
void registrarPaciente(){

    if(totalPacientes == MAX){
        printf("\nNo hay espacio para registrar mas pacientes.\n");
        return;
    }

    int i=totalPacientes;

    printf("\n========================================\n");
    printf("        REGISTRO DE PACIENTE\n");
    printf("========================================\n");

    printf("Nombre: ");
    scanf(" %[^\n]", nombre[i]);

    edad[i]=leerEnteroRango("Edad: ",1,120);
    dolor[i]=leerEnteroRango("Nivel de dolor (1-10): ",1,10);
    temperatura[i]=leerFloatRango("Temperatura (30.0 - 43.0): ",30,43);
    frecuenciaCardiaca[i]=leerEnteroRango("Frecuencia cardiaca (1-300): ",1,300);
    presion[i]=leerEnteroRango("Presion arterial (ej. 120): ",1,300);
    respiracion[i]=leerRespiracion();

    puntaje[i]=0;
    strcpy(prioridad[i],"Sin evaluar");
    atendido[i]=0;

    totalPacientes++;

    printf("\nPaciente registrado correctamente.\n");

}

//======================================
// FUNCION mostrarDatosPaciente(i)
// Muestra toda la informacion del
// paciente ubicado en la posicion "i".
//======================================
void mostrarDatosPaciente(int i){

    printf("\nNombre: %s\n",nombre[i]);
    printf("Edad: %d\n",edad[i]);
    printf("Dolor: %d\n",dolor[i]);
    printf("Temperatura: %.1f\n",temperatura[i]);
    printf("Frecuencia Cardiaca: %d\n",frecuenciaCardiaca[i]);
    printf("Presion arterial: %d\n",presion[i]);
    printf("Respiracion: %c\n",respiracion[i]);
    printf("Puntaje: %d\n",puntaje[i]);
    printf("Prioridad: %s\n",prioridad[i]);
    printf("Estado: %s\n", atendido[i]==1 ? "Atendido" : "En espera");

}

//======================================
// FUNCION mostrarPacientes()
// Muestra la lista completa de
// pacientes registrados, numerados.
//======================================
void mostrarPacientes(){

    if(totalPacientes==0){
        printf("\nNo existen pacientes registrados.\n");
        return;
    }

    printf("\n========================================\n");
    printf("          LISTA DE PACIENTES\n");
    printf("========================================\n");

    for(int i=0;i<totalPacientes;i++){
        printf("\n----- Paciente %d -----\n",i+1);
        mostrarDatosPaciente(i);
    }

    printf("\n========================================\n");

}

//======================================
// FUNCION buscarPaciente()
// Busca un paciente por nombre y
// muestra toda su informacion.
//======================================
void buscarPaciente(){

    char buscar[100];
    int encontrado=0;

    if(totalPacientes==0){
        printf("\nNo existen pacientes.\n");
        return;
    }

    printf("\nNombre a buscar: ");
    scanf(" %[^\n]",buscar);

    for(int i=0;i<totalPacientes;i++){

        if(strcmp(buscar,nombre[i])==0){

            printf("\n========================================\n");
            printf("          PACIENTE ENCONTRADO\n");
            printf("========================================\n");

            mostrarDatosPaciente(i);
            encontrado=1;

        }

    }

    if(encontrado==0)
        printf("\nPaciente no encontrado.\n");

}

//======================================
// FUNCION editarPaciente()
// Permite modificar los datos de un
// paciente ya registrado. Al terminar,
// recalcula el triaje automaticamente.
//======================================
void editarPaciente(){

    int pos;

    mostrarPacientes();

    if(totalPacientes==0)
        return;

    pos=leerEnteroRango("\nNumero del paciente a editar: ",1,totalPacientes);
    pos--;

    printf("\n========================================\n");
    printf("        EDITAR PACIENTE %d\n",pos+1);
    printf("========================================\n");

    printf("Nuevo nombre: ");
    scanf(" %[^\n]",nombre[pos]);

    edad[pos]=leerEnteroRango("Nueva edad: ",1,120);
    dolor[pos]=leerEnteroRango("Nuevo nivel de dolor (1-10): ",1,10);
    temperatura[pos]=leerFloatRango("Nueva temperatura (30.0 - 43.0): ",30,43);
    frecuenciaCardiaca[pos]=leerEnteroRango("Nueva frecuencia cardiaca (1-300): ",1,300);
    presion[pos]=leerEnteroRango("Nueva presion arterial (ej. 120): ",1,300);
    respiracion[pos]=leerRespiracion();

    printf("\nPaciente actualizado.\n");

    calcularTriaje();   // se recalcula el triaje automaticamente

}

//======================================
// FUNCION eliminarPaciente()
// Elimina un paciente y recorre el
// arreglo hacia la izquierda para
// llenar el espacio vacio.
//======================================
void eliminarPaciente(){

    int pos;

    mostrarPacientes();

    if(totalPacientes==0)
        return;

    pos=leerEnteroRango("\nNumero del paciente a eliminar: ",1,totalPacientes);
    pos--;

    for(int i=pos;i<totalPacientes-1;i++){
        strcpy(nombre[i],nombre[i+1]);
        edad[i]=edad[i+1];
        dolor[i]=dolor[i+1];
        temperatura[i]=temperatura[i+1];
        frecuenciaCardiaca[i]=frecuenciaCardiaca[i+1];
        presion[i]=presion[i+1];
        respiracion[i]=respiracion[i+1];
        puntaje[i]=puntaje[i+1];
        strcpy(prioridad[i],prioridad[i+1]);
        atendido[i]=atendido[i+1];
    }

    totalPacientes--;

    printf("\nPaciente eliminado correctamente.\n");

}


//====================================================
// MODULO 2: TRIAJE
//====================================================

//======================================
// FUNCION calcularTriaje()
// Calcula el puntaje de cada paciente
// segun sus signos vitales y asigna
// una prioridad de atencion.
//======================================
void calcularTriaje(){

    if(totalPacientes==0){
        printf("\nNo existen pacientes registrados.\n");
        return;
    }

    for(int i=0;i<totalPacientes;i++){

        puntaje[i]=0;

        if(edad[i]>=65)
            puntaje[i]+=2;

        if(dolor[i]>=8)
            puntaje[i]+=5;
        else if(dolor[i]>=5)
            puntaje[i]+=3;
        else
            puntaje[i]+=1;

        if(temperatura[i]>=39 || temperatura[i]<35)
            puntaje[i]+=3;
        else if(temperatura[i]>=38)
            puntaje[i]+=2;

        if(frecuenciaCardiaca[i]>120 || frecuenciaCardiaca[i]<50)
            puntaje[i]+=3;

        if(presion[i]>=140 || presion[i]<=90)
            puntaje[i]+=2;

        if(respiracion[i]=='S' || respiracion[i]=='s')
            puntaje[i]+=4;

        if(puntaje[i]>=15)
            strcpy(prioridad[i],"CRITICO");
        else if(puntaje[i]>=10)
            strcpy(prioridad[i],"URGENTE");
        else if(puntaje[i]>=6)
            strcpy(prioridad[i],"MODERADO");
        else
            strcpy(prioridad[i],"LEVE");

    }

    printf("\nTriaje calculado correctamente.\n");

}

//======================================
// FUNCION intercambiar(a, b)
// Intercambia toda la informacion de
// dos pacientes entre las posiciones
// "a" y "b" en los arreglos paralelos.
//======================================
void intercambiar(int a,int b){

    char texto[100];
    int entero;
    float decimal;
    char letra;

    strcpy(texto,nombre[a]); strcpy(nombre[a],nombre[b]); strcpy(nombre[b],texto);

    entero=edad[a]; edad[a]=edad[b]; edad[b]=entero;
    entero=dolor[a]; dolor[a]=dolor[b]; dolor[b]=entero;
    decimal=temperatura[a]; temperatura[a]=temperatura[b]; temperatura[b]=decimal;
    entero=frecuenciaCardiaca[a]; frecuenciaCardiaca[a]=frecuenciaCardiaca[b]; frecuenciaCardiaca[b]=entero;
    entero=presion[a]; presion[a]=presion[b]; presion[b]=entero;
    letra=respiracion[a]; respiracion[a]=respiracion[b]; respiracion[b]=letra;
    entero=puntaje[a]; puntaje[a]=puntaje[b]; puntaje[b]=entero;
    entero=atendido[a]; atendido[a]=atendido[b]; atendido[b]=entero;

    strcpy(texto,prioridad[a]); strcpy(prioridad[a],prioridad[b]); strcpy(prioridad[b],texto);

}

//======================================
// FUNCION ordenarCola()
// Ordena a los pacientes de mayor a
// menor puntaje usando Bubble Sort.
//======================================
void ordenarCola(){

    for(int i=0;i<totalPacientes-1;i++)
        for(int j=0;j<totalPacientes-1-i;j++)
            if(puntaje[j]<puntaje[j+1])
                intercambiar(j,j+1);

}

//======================================
// FUNCION mostrarCola()
// Primero ordena la cola con Bubble
// Sort y luego muestra unicamente a
// los pacientes que siguen en espera.
//======================================
void mostrarCola(){

    if(totalPacientes==0){
        printf("\nNo existen pacientes.\n");
        return;
    }

    ordenarCola();

    printf("\n========================================\n");
    printf("          COLA DE ATENCION\n");
    printf("========================================\n");

    for(int i=0;i<totalPacientes;i++){
        if(atendido[i]==0){
            printf("\n%d. %s",i+1,nombre[i]);
            printf("\nPrioridad: %s",prioridad[i]);
            printf("\nPuntaje: %d\n",puntaje[i]);
        }
    }

    printf("\n========================================\n");

}


//====================================================
// MODULO 3: ATENCION Y REPORTES
//====================================================

//======================================
// FUNCION atenderPaciente()
// Atiende al primer paciente que se
// encuentre en espera.
//======================================
void atenderPaciente(){

    if(totalPacientes==0){
        printf("\nNo existen pacientes registrados.\n");
        return;
    }

    for(int i=0;i<totalPacientes;i++){

        if(atendido[i]==0){

            atendido[i]=1;

            printf("\n========================================\n");
            printf("      PACIENTE ATENDIDO CORRECTAMENTE\n");
            printf("========================================\n");

            printf("Nombre: %s\n",nombre[i]);
            printf("Prioridad: %s\n",prioridad[i]);
            printf("Puntaje: %d\n",puntaje[i]);

            return;

        }
    }

    printf("\nTodos los pacientes ya fueron atendidos.\n");

}

//======================================
// FUNCION mostrarEstadisticas()
// Genera un reporte general con los
// totales, promedios y pacientes
// destacados del sistema.
//======================================
void mostrarEstadisticas(){

    int leves=0, moderados=0, urgentes=0, criticos=0;
    int atendidosTotal=0, pendientes=0;
    int sumaEdades=0;
    int mayorPuntaje=-1, indiceMayor=0;
    int edadMayor=0, edadMenor=150;

    if(totalPacientes==0){
        printf("\nNo existen pacientes.\n");
        return;
    }

    for(int i=0;i<totalPacientes;i++){

        sumaEdades+=edad[i];

        if(atendido[i]) atendidosTotal++;
        else pendientes++;

        if(strcmp(prioridad[i],"LEVE")==0) leves++;
        else if(strcmp(prioridad[i],"MODERADO")==0) moderados++;
        else if(strcmp(prioridad[i],"URGENTE")==0) urgentes++;
        else if(strcmp(prioridad[i],"CRITICO")==0) criticos++;

        if(puntaje[i]>mayorPuntaje){
            mayorPuntaje=puntaje[i];
            indiceMayor=i;
        }

        if(edad[i]>edadMayor) edadMayor=edad[i];
        if(edad[i]<edadMenor) edadMenor=edad[i];

    }

    printf("\n========================================\n");
    printf("            REPORTE GENERAL\n");
    printf("========================================\n");

    printf("Pacientes registrados : %d\n",totalPacientes);
    printf("Pacientes atendidos   : %d\n",atendidosTotal);
    printf("Pacientes pendientes  : %d\n",pendientes);

    printf("\n");

    printf("CRITICOS  : %d\n",criticos);
    printf("URGENTES  : %d\n",urgentes);
    printf("MODERADOS : %d\n",moderados);
    printf("LEVES     : %d\n",leves);

    printf("\n");

    printf("Edad promedio : %.2f\n",(float)sumaEdades/totalPacientes);
    printf("Paciente con mayor prioridad : %s\n",nombre[indiceMayor]);
    printf("Mayor puntaje : %d\n",mayorPuntaje);
    printf("Paciente mas joven : %d anios\n",edadMenor);
    printf("Paciente de mayor edad : %d anios\n",edadMayor);

    printf("========================================\n");

}
```
