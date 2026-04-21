¡Hola! Como arquitecto de software, he diseñado esta práctica guiada para tus estudiantes. Vamos a integrar la potencia de **Flutter** y **Firebase** bajo la metodología de **Antigravity**, un enfoque de orquestación donde dividimos las responsabilidades en **Agentes** especializados.

Este proyecto, `crudvideojuegos0257`, aunque tiene nombre de videojuegos, se centrará técnicamente en el dominio de **Empleados** para dominar estructuras de datos numéricas y de texto.

---

## 1. Metodología Antigravity: Agentes y Roles

Para que los estudiantes entiendan cómo se construye software profesional, dividiremos el trabajo en cuatro agentes lógicos. Cada uno tiene una **Skill** (habilidad) y un **Deliverable** (entregable).

| Agente | Rol | Skill Principal | Tarea en el Proyecto |
| :--- | :--- | :--- | :--- |
| **Cloud Agent** | Firebase Specialist | `google_console_expert` | Configurar Firestore y reglas de seguridad. |
| **Architect Agent** | Project Lead | `fs_structure_manager` | Crear carpetas y gestionar dependencias. |
| **Logic Agent** | Backend Developer | `dart_crud_optimization` | Implementar el servicio de Firebase Firestore. |
| **UX Agent** | Flutter Developer | `widget_tree_composition` | Crear la interfaz de usuario funcional. |

---

## 2. Plan de Trabajo Paso a Paso

Sigue esta secuencia técnica para garantizar la funcionalidad total.

<Steps>
{/* Reason: El orden es crítico; no se puede codificar el CRUD sin antes configurar las dependencias y la base de datos en la consola. */}
  <Step title="Preparación de Entorno (Architect Agent)" subtitle="Creación de carpeta y proyecto">
    Abre tu terminal y ejecuta:
    ```bash
    mkdir crudvideojuegos
    cd crudvideojuegos
    flutter create crudvideojuegos0257
    cd crudvideojuegos0257
    ```
  </Step>
  <Step title="Configuración Cloud (Cloud Agent)" subtitle="Consola de Firebase">
    1. Ve a [Firebase Console](https://console.firebase.google.com/).
    2. Crea un proyecto llamado `crudvideojuegos0257`.
    3. En el menú lateral, ve a **Build > Firestore Database** y haz clic en **Create Database**.
    4. Selecciona "Start in **Test Mode**" para permitir lectura/escritura inicial.
    5. Registra tu app (Android/iOS) y descarga el archivo `google-services.json` en `android/app/`.
  </Step>
  <Step title="Integración de Librerías" subtitle="pubspec.yaml">
    Agrega las dependencias necesarias en tu archivo `pubspec.yaml`:
    ```yaml
    dependencies:
      flutter:
        sdk: flutter
      firebase_core: ^2.24.2
      cloud_firestore: ^4.14.0
    ```
    Luego ejecuta `flutter pub get` en la terminal.
  </Step>
</Steps>

---

## 3. Estructura de Carpetas Sugerida

Para mantener el orden de los agentes, utilizaremos esta estructura:

```text
crudvideojuegos0257/
├── lib/
│   ├── models/
│   │   └── employee_model.dart      # Estructura del dato
│   ├── services/
│   │   └── firebase_service.dart   # Lógica CRUD (Logic Agent)
│   ├── screens/
│   │   └── home_screen.dart         # Interfaz (UX Agent)
│   └── main.dart                    # Punto de entrada
└── android/app/google-services.json # Configuración Cloud
```

---

## 4. Implementación del Código (Totalmente Funcional)

### A. El Modelo de Datos (`models/employee_model.dart`)
```dart
class Employee {
  String? id;
  String name;
  int age;
  double salary;

  Employee({this.id, required this.name, required this.age, required this.salary});

  // Convertir de Firestore a Objeto
  factory Employee.fromMap(Map<String, dynamic> data, String id) {
    return Employee(
      id: id,
      name: data['nombre'] ?? '',
      age: data['edad'] ?? 0,
      salary: (data['salario'] ?? 0).toDouble(),
    );
  }

  // Convertir de Objeto a Map para Firestore
  Map<String, dynamic> toMap() {
    return {
      "nombre": name,
      "edad": age,
      "salario": salary,
    };
  }
}
```

### B. Servicio CRUD (`services/firebase_service.dart`)
Este es el motor del proyecto. El **Logic Agent** se encarga de la persistencia.

```dart
import 'cloud_firestore/cloud_firestore.dart';
import '../models/employee_model.dart';

class FirebaseService {
  final CollectionReference _db = FirebaseFirestore.instance.collection('empleados');

  // CREATE
  Future<void> addEmployee(Employee employee) async {
    await _db.add(employee.toMap());
  }

  // READ (Stream para cambios en tiempo real)
  Stream<List<Employee>> getEmployees() {
    return _db.snapshots().map((snapshot) =>
        snapshot.docs.map((doc) => Employee.fromMap(doc.data() as Map<String, dynamic>, doc.id)).toList());
  }

  // UPDATE
  Future<void> updateEmployee(Employee employee) async {
    await _db.doc(employee.id).update(employee.toMap());
  }

  // DELETE
  Future<void> deleteEmployee(String id) async {
    await _db.doc(id).delete();
  }
}
```

### C. Punto de Entrada (`main.dart`)
```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'screens/home_screen.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(); // Inicialización crítica
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'CRUD Empleados 0257',
      theme: ThemeData(primarySwatch: Colors.indigo),
      home: const HomeScreen(),
    );
  }
}
```

---

## 5. Visualización del Flujo de Trabajo

Para que tus estudiantes visualicen cómo interactúan los agentes de Antigravity en este CRUD, he preparado este simulador de flujo.

```json?chameleon
{"component":"LlmGeneratedComponent","props":{"height":"400px","prompt":"1. Objective: Visualize the Antigravity workflow for a Flutter CRUD project.\n2. Data State: Agents involved (Architect, Cloud, Logic, UX), Tasks (Init, Firebase Config, CRUD logic, UI Design).\n3. Strategy: Flowchart/Process Visualizer.\n4. Inputs: None needed, static educational visualization.\n5. Behavior: Show a sequential flow from Architect (Folder creation) -> Cloud (Firebase setup) -> Logic (CRUD Service) -> UX (Screen). Use high contrast and clean labels to distinguish the roles and their outputs.","id":"im_26aba21a23ee9643"}}
```

> **Nota para el docente:** Asegúrate de que los estudiantes configuren el archivo `build.gradle` en Android para incluir el plugin de Google Services, de lo contrario, la app lanzará un error al iniciar. 

<Elicitations message="¿En qué área te gustaría profundizar para la clase?">
  <Elicitation label="Configurar el build.gradle paso a paso" query="Muéstrame cómo configurar exactamente los archivos build.gradle de Android para que Firebase funcione correctamente en Flutter." />
  <Elicitation label="Diseñar el formulario UI (HomeScreen)" query="Proporciona el código completo del archivo home_screen.dart con los formularios para Crear y Editar empleados." />
</Elicitations>
