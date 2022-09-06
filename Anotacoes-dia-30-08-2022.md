troca de variáveis utilizando ponteiros
 compilador online de C: [Online C Compiler - online editor (onlinegdb.com)](https://www.onlinegdb.com/online_c_compiler#)
ordenação com ponteiros
referencia sobre ponteiros em C: [Linguagem C: endereços e ponteiros (usp.br)](https://www.ime.usp.br/~pf/algoritmos/aulas/pont.html)
#include<stdio.h>

int main(){
int x,y,z;

//printf("digite o valor de X\n");
scanf("%d",&x);
//printf("digite o valor de Y\n");
scanf("%d",&y);
//printf("digite o valor de Z\n");
scanf("%d",&z);
ordena(&x,&y,&z); // criar função ordena que ordene os numeros do menor para o maior
printf("%d - %d - %d",x,y,z);
return 0;
}

entrada
453
220
321

saida
345
022
123
Resolução:

#include<stdio.h>

void ordena(int *a, int *b, int *c){
    int temp;
    if(*b < *a){
        temp = *a; 
        *a = *b; 
        *b=temp;
    } if(*c < *a){
        temp = *a;
        *a = *c;
        *c = temp;
    } if(*c < *b){
        temp = *b;
        *b = *c;
        *c = temp;
    }
    
}

int main(){
int x,y,z;

//printf("digite o valor de X\n");
scanf("%d",&x);
//printf("digite o valor de Y\n");
scanf("%d",&y);
//printf("digite o valor de Z\n");
scanf("%d",&z);

ordena(&x,&y,&z);
printf("%d - %d - %d",x,y,z);
return 0;
}