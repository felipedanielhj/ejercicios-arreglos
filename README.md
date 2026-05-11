import java.util.Scanner;

// Ejercicio 1: RegistroIP
class RegistroIP {
    private String direccionIP;
    private String horaAcceso;
    private boolean permitida;

    public RegistroIP(String direccionIP, String horaAcceso, boolean permitida) {
        this.direccionIP = direccionIP;
        this.horaAcceso = horaAcceso;
        this.permitida = permitida;
    }

    public String getDireccionIP()        { return direccionIP; }
    public String getHoraAcceso()         { return horaAcceso; }
    public boolean isPermitida()          { return permitida; }

    public void setDireccionIP(String d)  { this.direccionIP = d; }
    public void setHoraAcceso(String h)   { this.horaAcceso = h; }
    public void setPermitida(boolean p)   { this.permitida = p; }

    public void mostrarEstado() {
        System.out.println("IP: " + direccionIP + " | Hora: " + horaAcceso
                + " | Acceso: " + (permitida ? "PERMITIDO" : "DENEGADO"));
    }
}

// Ejercicio 2: SistemaSeguridad
class SistemaSeguridad {
    private String nombreSistema;
    private int intentosFallidos;

    public SistemaSeguridad(String nombreSistema) {
        this.nombreSistema = nombreSistema;
        this.intentosFallidos = 0;
    }

    public String getNombreSistema()       { return nombreSistema; }
    public int getIntentosFallidos()       { return intentosFallidos; }
    public void setNombreSistema(String n) { this.nombreSistema = n; }

    public void registrarIntentoFallido()  { intentosFallidos++; }
    public void reiniciarContador()        { intentosFallidos = 0; }

    public void mostrarEstado() {
        System.out.println("Sistema: " + nombreSistema
                + " | Intentos fallidos: " + intentosFallidos
                + " | Estado: " + (intentosFallidos >= 3 ? "BLOQUEADO" : "ACTIVO"));
    }
}

// Ejercicio 3: SensorTemperatura
class SensorTemperatura {
    private String idSensor;
    private double valorActual;
    private String unidad;

    public SensorTemperatura(String idSensor, double valorActual, String unidad) {
        this.idSensor = idSensor;
        this.valorActual = valorActual;
        this.unidad = unidad;
    }

    public String getIdSensor()          { return idSensor; }
    public double getValorActual()       { return valorActual; }
    public String getUnidad()            { return unidad; }

    public void setValorActual(double v) { this.valorActual = v; }
    public void setUnidad(String u)      { this.unidad = u; }

    public void mostrarLectura() {
        System.out.println("Sensor [" + idSensor + "]: " + valorActual + " " + unidad);
    }
}

// Ejercicio 4: ProductoDigital
class ProductoDigital {
    private String nombre;
    private double precio;
    private int stock;

    public ProductoDigital(String nombre, double precio, int stock) {
        this.nombre = nombre;
        this.precio = precio > 0 ? precio : 0;
        this.stock  = stock  > 0 ? stock  : 0;
    }

    public String getNombre() { return nombre; }
    public double getPrecio() { return precio; }
    public int    getStock()  { return stock; }

    public void setPrecio(double p) {
        if (p > 0) precio = p;
        else System.out.println("Advertencia: el precio debe ser positivo.");
    }
    public void setStock(int s) {
        if (s >= 0) stock = s;
        else System.out.println("Advertencia: el stock no puede ser negativo.");
    }

    public void mostrarInfo() {
        System.out.println("Producto: " + nombre + " | Precio: $" + precio + " | Stock: " + stock);
    }
}

public class Main {

    static Scanner sc = new Scanner(System.in);
    static final int MAX = 3;

    public static void main(String[] args) {
        int opcion;
        do {
            System.out.println("\n===== MENU PRINCIPAL =====");
            System.out.println("1. Gestion de Registros IP");
            System.out.println("2. Gestion de Sistemas de Seguridad");
            System.out.println("3. Gestion de Sensores de Temperatura");
            System.out.println("4. Gestion de Productos Digitales");
            System.out.println("0. Salir");
            System.out.print("Seleccione: ");
            opcion = Integer.parseInt(sc.nextLine());

            switch (opcion) {
                case 1 -> menuRegistroIP();
                case 2 -> menuSistemaSeguridad();
                case 3 -> menuSensorTemperatura();
                case 4 -> menuProductoDigital();
                case 0 -> System.out.println("Hasta luego.");
                default -> System.out.println("Opcion invalida.");
            }
        } while (opcion != 0);
    }

    // Ejercicio 1: RegistroIP
    static void menuRegistroIP() {
        RegistroIP[] registros = new RegistroIP[MAX];

        for (int i = 0; i < registros.length; i++) {
            System.out.print("Ingrese la IP #" + (i + 1) + ": ");
            String ip = sc.nextLine();
            System.out.print("Hora de acceso: ");
            String hora = sc.nextLine();
            System.out.print("Acceso permitido? (true/false): ");
            boolean perm = Boolean.parseBoolean(sc.nextLine());
            registros[i] = new RegistroIP(ip, hora, perm);
        }

        int sub;
        do {
            System.out.println("\n-- Submenu RegistroIP --");
            System.out.println("1. Mostrar todos los registros");
            System.out.println("2. Cambiar estado de permiso (por indice)");
            System.out.println("3. Cambiar hora de acceso   (por indice)");
            System.out.println("0. Volver");
            System.out.print("Opcion: ");
            sub = Integer.parseInt(sc.nextLine());

            switch (sub) {
                case 1 -> {
                    for (int i = 0; i < registros.length; i++)
                        registros[i].mostrarEstado();
                }
                case 2 -> {
                    System.out.print("Indice (0 a " + (MAX - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    System.out.print("Nuevo estado permitido? (true/false): ");
                    registros[idx].setPermitida(Boolean.parseBoolean(sc.nextLine()));
                    System.out.println("Actualizado.");
                }
                case 3 -> {
                    System.out.print("Indice (0 a " + (MAX - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    System.out.print("Nueva hora: ");
                    registros[idx].setHoraAcceso(sc.nextLine());
                    System.out.println("Actualizado.");
                }
            }
        } while (sub != 0);
    }

    // Ejercicio 2: SistemaSeguridad
    static void menuSistemaSeguridad() {
        SistemaSeguridad[] sistemas = new SistemaSeguridad[MAX];
        int indice = 0;

        int sub;
        do {
            System.out.println("\n-- Submenu SistemaSeguridad --");
            System.out.println("1. Agregar sistema");
            System.out.println("2. Registrar intento fallido (por indice)");
            System.out.println("3. Reiniciar contador        (por indice)");
            System.out.println("4. Mostrar estado            (por indice)");
            System.out.println("0. Volver");
            System.out.print("Opcion: ");
            sub = Integer.parseInt(sc.nextLine());

            switch (sub) {
                case 1 -> {
                    if (indice < MAX) {
                        System.out.print("Nombre del sistema: ");
                        String nombre = sc.nextLine();
                        sistemas[indice] = new SistemaSeguridad(nombre);
                        System.out.println("Sistema registrado en posicion " + indice + ".");
                        indice++;
                    } else {
                        System.out.println("No hay mas espacio en el arreglo.");
                    }
                }
                case 2 -> {
                    System.out.print("Indice del sistema (0 a " + (indice - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    if (idx >= 0 && idx < indice) {
                        sistemas[idx].registrarIntentoFallido();
                        sistemas[idx].mostrarEstado();
                    } else System.out.println("Indice invalido.");
                }
                case 3 -> {
                    System.out.print("Indice del sistema (0 a " + (indice - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    if (idx >= 0 && idx < indice) {
                        sistemas[idx].reiniciarContador();
                        System.out.println("Contador reiniciado.");
                    } else System.out.println("Indice invalido.");
                }
                case 4 -> {
                    System.out.print("Indice del sistema (0 a " + (indice - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    if (idx >= 0 && idx < indice)
                        sistemas[idx].mostrarEstado();
                    else System.out.println("Indice invalido.");
                }
            }
        } while (sub != 0);
    }

    // Ejercicio 3: SensorTemperatura
    static void menuSensorTemperatura() {
        SensorTemperatura[] sensores = new SensorTemperatura[MAX];
        int indice = 0;

        int sub;
        do {
            System.out.println("\n-- Submenu SensorTemperatura --");
            System.out.println("1. Agregar sensor");
            System.out.println("2. Actualizar valor de un sensor (por indice)");
            System.out.println("3. Cambiar unidad de un sensor   (por indice)");
            System.out.println("4. Mostrar sensor                (por indice)");
            System.out.println("0. Volver");
            System.out.print("Opcion: ");
            sub = Integer.parseInt(sc.nextLine());

            switch (sub) {
                case 1 -> {
                    if (indice < MAX) {
                        System.out.print("ID del sensor: ");
                        String id = sc.nextLine();
                        System.out.print("Valor actual: ");
                        double valor = Double.parseDouble(sc.nextLine());
                        System.out.print("Unidad (C / F / K): ");
                        String unidad = sc.nextLine();
                        sensores[indice] = new SensorTemperatura(id, valor, unidad);
                        System.out.println("Sensor registrado en posicion " + indice + ".");
                        indice++;
                    } else {
                        System.out.println("No hay mas espacio en el arreglo.");
                    }
                }
                case 2 -> {
                    System.out.print("Indice del sensor (0 a " + (indice - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    if (idx >= 0 && idx < indice) {
                        System.out.print("Nuevo valor: ");
                        sensores[idx].setValorActual(Double.parseDouble(sc.nextLine()));
                        System.out.println("Actualizado.");
                    } else System.out.println("Indice invalido.");
                }
                case 3 -> {
                    System.out.print("Indice del sensor (0 a " + (indice - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    if (idx >= 0 && idx < indice) {
                        System.out.print("Nueva unidad: ");
                        sensores[idx].setUnidad(sc.nextLine());
                        System.out.println("Actualizado.");
                    } else System.out.println("Indice invalido.");
                }
                case 4 -> {
                    System.out.print("Indice del sensor (0 a " + (indice - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    if (idx >= 0 && idx < indice)
                        sensores[idx].mostrarLectura();
                    else System.out.println("Indice invalido.");
                }
            }
        } while (sub != 0);
    }

    // Ejercicio 4: ProductoDigital
    static void menuProductoDigital() {
        ProductoDigital[] productos = new ProductoDigital[MAX];

        for (int i = 0; i < productos.length; i++) {
            System.out.print("Nombre del producto #" + (i + 1) + ": ");
            String nombre = sc.nextLine();
            System.out.print("Precio: ");
            double precio = Double.parseDouble(sc.nextLine());
            System.out.print("Stock: ");
            int stock = Integer.parseInt(sc.nextLine());
            productos[i] = new ProductoDigital(nombre, precio, stock);
        }

        int sub;
        do {
            System.out.println("\n-- Submenu ProductoDigital --");
            System.out.println("1. Mostrar todos los productos");
            System.out.println("2. Actualizar precio (por indice)");
            System.out.println("3. Actualizar stock  (por indice)");
            System.out.println("0. Volver");
            System.out.print("Opcion: ");
            sub = Integer.parseInt(sc.nextLine());

            switch (sub) {
                case 1 -> {
                    for (int i = 0; i < productos.length; i++)
                        productos[i].mostrarInfo();
                }
                case 2 -> {
                    System.out.print("Indice del producto (0 a " + (MAX - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    System.out.print("Nuevo precio: ");
                    productos[idx].setPrecio(Double.parseDouble(sc.nextLine()));
                    System.out.println("Actualizado.");
                }
                case 3 -> {
                    System.out.print("Indice del producto (0 a " + (MAX - 1) + "): ");
                    int idx = Integer.parseInt(sc.nextLine());
                    System.out.print("Nuevo stock: ");
                    productos[idx].setStock(Integer.parseInt(sc.nextLine()));
                    System.out.println("Actualizado.");
                }
            }
        } while (sub != 0);
    }
}
