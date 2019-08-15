# **PRAKTIKUM GRAFIKA KOMPUTER**

## **Pertemuan 2 : Window, Sistem Koordinat, dan Objek 2 Dimensi**

### Window
Window adalah canvas untuk menempatkan objek.
Fungsi untuk memunculkan window (Display)
```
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

    int main(void) {
    //Fungsi Display
    GLFWwindow* window;
    glfwSetErrorCallback(error_callback);
    if (!glfwInit())
    exit(EXIT_FAILURE);
    window = glfwCreateWindow(640, 480, "Simple example", NULL, NULL);
    if (!window){
      glfwTerminate();
      exit(EXIT_FAILURE);
    }
    glfwMakeContextCurrent(window);
    glfwSwapInterval(1);
    glfwSetKeyCallback(window, key_callback);
    while (!glfwWindowShouldClose(window)){
      int width, height;
      glfwGetFramebufferSize(window, &width, &height);
      glViewport(0, 0, width, height);
      //Isi tampilan
      glfwSwapBuffers(window);
      glfwPollEvents();
    }
    //Fungsi Exit
    glfwDestroyWindow(window);
    glfwTerminate();
    exit(EXIT_SUCCESS);
    }
```
Untuk mengatur ukuran window yang ingin ditampilkan maka window didefinisikan dalam fungsi berikut:
```
window = glfwCreateWindow(800, 800, "Judul Window", NULL, NULL);
```
Sedangkan untuk mengatur titik awal penghitungan koordinat objek dimulai dapat dilakukan dengan glViewport
```
glViewport(0, 0, width, height);
```
Dua parameter pertama glViewport mengatur lokasi sudut kiri bawah window. Parameter ketiga dan keempat mengatur lebar dan tinggi window dan umumnya sama dengan ukuran window GLFW.

Contoh : Membuat segitiga hijau
>       glBegin(GL_TRIANGLES);
>       glColor3d(0, 255, 0);
>       glVertex3f(-0.6f, -0.4f, 0.f);
>       glVertex3f(0.6f, -0.4f, 0.f);
>       glVertex3f(0.f, 0.6f, 0.f);
>       glEnd();

### Sistem Koordinat
### Objek 2 Dimensi
