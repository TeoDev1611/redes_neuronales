# 🧠 Redes Neuronales desde Cero

Proyectos educativos que construyen redes neuronales usando **solo NumPy** para entender la conexión entre **Álgebra Lineal** y **Machine Learning**.

---

## 📦 Instalación

```bash
pip install numpy matplotlib
```

---

## 📚 Proyectos

### **Proyecto 1: Neurona Simple**

**¿Qué hace?**  
Una sola neurona que aprende la función lógica AND.

**¿Qué aprenderás?**
- Forward propagation (multiplicación matricial)
- Gradient descent (actualización de pesos)
- Función sigmoid
- Cómo una neurona "aprende"

**Arquitectura:**
```
Input (2) → Neurona (1) → Output (1)
```

**Datos:** 4 ejemplos (tabla de verdad AND)  
**Parámetros:** 3 (2 pesos + 1 bias)  
**Resultado esperado:** 100% accuracy en ~10,000 épocas

**Álgebra lineal usada:**
- Producto matriz-vector: `Z = X·W + b`
- Transpuesta: `X.T` para calcular gradientes

---

### **Proyecto 2: Clasificador de Estudiantes**

**¿Qué hace?**  
Predice si un estudiante aprobará basándose en horas de estudio, asistencia y tareas.

**¿Qué aprenderás?**
- Red neuronal con capa oculta
- Backpropagation en múltiples capas
- Normalización de datos
- ReLU y Sigmoid
- Patrones no lineales

**Arquitectura:**
```
Input (3) → Hidden (4 neuronas) → Output (1)
```

**Datos:** 100 estudiantes con 3 características cada uno  
**Parámetros:** 21 (12 + 4 bias en capa 1, 4 + 1 bias en capa 2)  
**Resultado esperado:** ~98% accuracy en 5,000 épocas

**Álgebra lineal usada:**
- Productos matriciales en cadena: `Z1 = X·W1 + b1`, `Z2 = A1·W2 + b2`
- Transpuestas múltiples en backpropagation
- Broadcasting para bias

---

## 🧮 Conceptos de Álgebra Lineal

| Concepto | Uso en Redes Neuronales |
|----------|------------------------|
| **Producto matricial** | Calcular activaciones (`Z = X·W`) |
| **Transpuesta** | Calcular gradientes en backprop |
| **Vectores** | Representar datos y activaciones |
| **Broadcasting** | Añadir bias a cada ejemplo |

---

## 📊 Diferencias entre Proyectos

| Aspecto | Proyecto 1 | Proyecto 2 |
|---------|-----------|------------|
| **Capas** | 1 neurona | 2 capas (3→4→1) |
| **Datos** | 4 ejemplos simples | 100 ejemplos realistas |
| **Parámetros** | 3 | 21 |
| **Activación** | Solo Sigmoid | ReLU + Sigmoid |
| **Capacidad** | Patrones lineales | Patrones complejos |

---

## 🎯 ¿Para quién es esto?

- Estudiantes que quieren entender ML profundamente
- Personas que saben álgebra lineal y quieren aplicarla
- Cualquiera con curiosidad por cómo funciona la IA

**Conocimientos previos:**
- ✅ Álgebra lineal básica (matrices, vectores)
- ✅ Python básico
- ⚠️ NO se requiere experiencia en ML

---

## 📖 Recursos Recomendados

- 🎥 [3Blue1Brown - Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) - **¡Empieza aquí!**
- 🎥 [StatQuest - Neural Networks](https://www.youtube.com/c/joshstarmer)
- 🎮 [TensorFlow Playground](https://playground.tensorflow.org/) - Visualiza redes interactivas

---

## 📄 Licencia

MIT License - Libre para usar y aprender

---

**¡Feliz aprendizaje! 🚀**