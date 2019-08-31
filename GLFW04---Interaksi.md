Pada modul kali ini, kita akan melihat beberapa sarana interaksi yang mungkin dibuat dengan GLFW.

## _Event_ dan _Callback_
Pada sisi komputer, segala sesuatu yang dilakukan oleh pengguna saat berinteraksi dengan komputer disebut sebagai _event_. Ada banyak _event_ yang mungkin terjadi, seperti tombol yang ditekan pada _keyboard_, tombol yang ditekan pada _mouse_, bahkan perubahan ukuran _window_ yang dilakukan oleh pengguna. Agar dapat berjalan secara interaktif, suatu aplikasi harus merespons _event_ yang terjadi melalui suatu fungsi yang disebut sebagai fungsi _callback_. Lazimnya, ada satu fungsi _callbacks_ yang bertanggung jawab untuk merespons setiap jenis _event_ yang terjadi. 

Sebagai sebuah _windowing_ API yang mendukung OpenGL, GLFW memiliki beberapa jenis _callbacks_ bawaan yang dapat digunakan oleh Anda. Pada dasarnya, yang perlu Anda lakukan adalah membuat implementasi dari fungsi _callbacks_ dan mendaftarkannya di dalam program. Setelah itu, setiap kali suatu _event_ terjadi, program akan memanggil fungsi _callbacks_ yang sesuai. Apabila Anda tidak mendaftarkan fungsi _callbacks tersebut, _event_ tersebut akan diabaikan oleh program. 

## _Callback_ yang Didukung pada GLFW
Ada dua jenis _callback_ yang akan kita coba pada sesi kali ini. Jenis pertama adalah yang berhubungan dengan alat masukan, sedangkan jenis kedua adalah yang berhubungan dengan _window_. 

Jenis pertama terbagi menjadi:
* glfwSetKeyCallback: tombol pada keyboard.
* glfwSetCharCallback: _text stream_ pada keyboard.
* glfwSetCursorPosCallback: perubahan posisi kursor pada layar.
* glfwSetCursorEnterCallback: kursor keluar atau masuk dari window.
* glfwSetMouseButtonCallback: tombol yang ditekan pada mouse.
* glfwSetScrollCallback: tombol _scroll_ pada mouse.
* glfwSetJoystickCallback: mengecek apakah ada _joystick_ yang terhubung.

Jenis kedua terbagi menjadi:
* glfwSetWindowCloseCallback: jendela ditutup.
* glfwSetWindowSizeCallback: ukuran jendela diubah.
* glfwSetFramebufferSizeCallback: ukuran _framebuffer_ diubah.
* glfwSetWindowContentScaleCallback: rasio jendela diubah.
* glfwSetWindowPosCallback: posisi koordinat jendela diubah.
* glfwSetWindowIconifyCallback: jendela di-_minimize_.
* glfwSetWindowMaximizeCallback: jendela di-_maximize_.
* glfwSetWindowFocusCallback: jendela aktif atau tidak aktif.

