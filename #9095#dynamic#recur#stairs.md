#include <stdio.h> 

int dynmc[12]={0, 1, 2, 4}; 

int main(){ 

    int T,n; 
    scanf("%d", &T); 

 
    for (int i=4;i<=11; i++) dynmc[i]= dynmc[i-1]+dynmc[i-2]+dynmc[i-3]; 
    while(T--){ 
 		scanf("%d",&n); 
 		printf("%d\n", dynmc[n]); 
    } 
} 

