import java.util.Scanner;

public class ReajusteSalarial {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Digite o salário atual do colaborador: ");
        double salarioAtual = sc.nextDouble();

        double percentual = 0;

   
        if (salarioAtual <= 280) {
            percentual = 0.20; // 20%
        } else if (salarioAtual <= 700) {
            percentual = 0.15; // 15%
        } else if (salarioAtual <= 1500) {
            percentual = 0.10; // 10%
        } else {
            percentual = 0.05; // 5%
        }


        double valorAumento = salarioAtual * percentual;
        double novoSalario = salarioAtual + valorAumento;

        double inflacao = 0.038; // 3,8%
        double aumentoReal = (novoSalario / (1 + inflacao)) - salarioAtual;


        System.out.println("\n--- RESULTADO ---");
        System.out.printf("1 - Salário antes do reajuste: R$ %.2f%n", salarioAtual);
        System.out.printf("2 - Percentual de aumento aplicado: %.0f%%%n", percentual * 100);
        System.out.printf("3 - Valor do aumento: R$ %.2f%n", valorAumento);
        System.out.printf("4 - Novo salário após o aumento: R$ %.2f%n", novoSalario);
        System.out.printf("5 - Aumento real (descontada a inflação): R$ %.2f%n", aumentoReal);

        sc.close();
    }
}
