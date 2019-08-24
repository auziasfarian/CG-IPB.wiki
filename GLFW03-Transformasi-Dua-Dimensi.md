# **PRAKTIKUM GRAFIKA KOMPUTER**

## **Pertemuan 3 : Transformasi 2 Dimensi**

### Translasi

Translasi adalah memindahkan suatu objek sepanjang garis lurus dari suatu koordinat tertentu ke koordinat lain. Operasi yang digunakan biasanya penjumlahan atau pengurangan oleh suatu vektor tertentu. Bentuk persamaannya dapat ditulis sebagai berikut.

![](https://github.com/auziasfarian/CG-IPB/blob/master/01.%20GLFW/03%20-%20Transformasi%20Dua%20Dimensi/Translation.PNG)

Di GLFW terdapat fungsi untuk melakukan translasi yaitu :

```cpp
glTranslatef(xValue, yValue, zValue);
```

Contoh penggunaan translasi di GLFW : 

```cpp
#include <GLFW/glfw3.h>
#include <stdlib.h>
#include <stdio.h>

static void error_callback(int error, const char* description) {
    fputs(description, stderr);
    }
static void key_callback(GLFWwindow* window, int key, int scancode, int action, int mods){
    if (key == GLFW_KEY_ESCAPE && action == GLFW_PRESS)
    glfwSetWindowShouldClose(window, GL_TRUE);
    }

void setup_viewport(GLFWwindow* window)
{
    // setting viewports size, projection etc
    float ratio;
    int width, height;
    glfwGetFramebufferSize(window, &width, &height);
    ratio = width / (float) height;
    glViewport(0, 0, width, height);

    glClear(GL_COLOR_BUFFER_BIT);
    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    glOrtho(0, 800, 800, 0, 1.f, -1.f);
    glMatrixMode(GL_MODELVIEW);
    glLoadIdentity();
}

void display()  {
  glClear(GL_COLOR_BUFFER_BIT);

  glFlush();
}

int main(void) {
    //Window
    GLFWwindow* window;
    glfwSetErrorCallback(error_callback);

    if (!glfwInit())exit(EXIT_FAILURE);
    window = glfwCreateWindow(640, 480, "Simple Example", NULL, NULL);

    if (!window){
        glfwTerminate();
        exit(EXIT_FAILURE);
        }

    glfwMakeContextCurrent(window);
    glfwSwapInterval(1);
    glfwSetKeyCallback(window, key_callback);

    while (!glfwWindowShouldClose(window)){
        setup_viewport(window);
        display();

        glTranslatef(100,0,0); // Bergeser ke kanan 100
        glBegin(GL_TRIANGLES);
            glColor3d(0, 255, 0);
            glVertex2d(400, 0);
            glVertex2d(0, 800);
            glVertex2d(800, 800);
        glEnd();

        glfwSwapBuffers(window);
        glfwPollEvents();
        }

    //Fungsi Exit
    glfwDestroyWindow(window);
    glfwTerminate();
    exit(EXIT_SUCCESS);
 }
```
### Rotasi

Rotasi adalah operasi yang menyebabkan objek bergerak berputar pada titik pusat atau pada sumbu putar yang dipilih berdasarkan sudut putaran tertentu. Bentuk persamaannya dapat ditulis sebagai berikut.

![](https://github.com/auziasfarian/CG-IPB/blob/master/01.%20GLFW/03%20-%20Transformasi%20Dua%20Dimensi/Rotation.png)

Di GLFW terdapat fungsi untuk melakukan rotasi yaitu :

```cpp
glRotatef(angleRotatation, xValue, yValue, zValue);
```
Angle (+) berarti searah dengan jarum jam dan (-) berlawanan arah dengan jarum jam. 
Contoh penggunaan rotasi di GLFW :

```cpp
    glRotatef(-30, 0, 0, 1); // Berputar 30 derajat anticlockwise pada titik pusat (0,0)
glBegin(GL_TRIANGLES);
    glColor3d(0, 255, 0);
    glVertex2d(0, 0);
    glVertex2d(0, 800);
    glVertex2d(800, 800);
glEnd();
```

### Skala

Skala diunakan untuk mengubah ukuran suatu objek. Operasi yang digunakan adalah perkalian. Bentuk persamaannya dapat ditulis sebagai berikut.

![](https://github.com/auziasfarian/CG-IPB/blob/master/01.%20GLFW/03%20-%20Transformasi%20Dua%20Dimensi/Scaling.png)

Di GLFW terdapat fungsi untuk melakukan skala yaitu :

```cpp
glScalef(xValue, yValue, zValue);
```

Contoh penggunaan skala di GLFW :

```cpp
   glScalef(0.75,0.25,1); // Sumbu X diperkecil menjadi 0.75 dan sumbu Y diperkecil menjadi 0.25
glBegin(GL_TRIANGLES);
   glColor3d(0, 255, 0);
   glVertex2d(400, 0);
   glVertex2d(0, 800);
   glVertex2d(800, 800);
glEnd();
```

### Latihan

Coba kombinasikan ketiga transformasi di atas. **Clue** : bisa pakai fungsi **glPushMatrix()** dan **glPopMatrix()**. 

