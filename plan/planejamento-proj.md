**Planejamento de projeto**

### **Tema: Walkthrough em Realidade Aumentada \- Cenário 3D em 360°**

**O que é:** Uma cena imersiva de uma sala de aula onde o usuário pode girar a câmera (celular) em 360° no celular/VR para observar.

**Ferramentas:**   
[AR.js](http://AR.js) \- biblioteca de codigos para RV direta pelo navegador,    
A-Frame (framework WebXR baseado em [Three.js](http://Three.js))...  
APP: RealityScan 

**Foco:** Realidade Virtual e Aumentada, iluminação, cenários 3D e aplicação em projeto de arquitetura.

### **Ambiente**

Sala de aula

### **Fluxo de trabalho**

**1\. Captura com o RealityScan** 

**Escaneamento Orientado em Tempo Real:**  
Ao mover o celular ao redor do ambiente ou objeto arquitetônico, o aplicativo mostra uma nuvem de pontos colorida (verde, amarelo e vermelho) que indica onde faltam fotos ou onde a qualidade está boa.  
**Processamento na Nuvem:**  
Ao finalizar as fotos (cerca de 30 a 100 capturas), o app envia os dados para os servidores da Epic Games. O modelo 3D com malha e textura 4K fica pronto automaticamente em cerca de 10 a 20 minutos.  
**Exportação Direta:**  
O aplicativo permite exportar diretamente para sua conta do Sketchfab ou baixar o arquivo .glb / .fbx diretamente para o seu dispositivo.

**2\. Otimização no Blender**   
Os modelos gerados pelo RealityScan possuem alto nível de detalhe e superfícies texturizadas de alta qualidade, mas costumam vir com contagem de polígonos elevada.

**Importe** o .glb gerado pelo RealityScan no Blender.  
**Aplique o modificador Decimate** para reduzir os triângulos para um arquivo leve (menos de 15 MB).  
**Garanta que o pivô do modelo** esteja no centro (0,0,0) e exporte como maquete\_realityscan.glb.

**3\. Integração em WebAR (A-Frame \+ [AR.js](http://AR.js))**  
Criar o HTML

Image based render  
IBV

# Feitos

A ideia inicial era proporcionar iteratividade entre o usuario e a cena. Mas no final fizemos apenas uma cena passando por todo ambiente e proporcionando a visita no local.

Modelagem: Fizemos a modelagem da sala e dos objetos pelo Revit.  
Iluminação e textura: Fizemos ajustes no Blender  
Perspectivas e vistas: Fizemos apenas uma cena passando por todo ambiente e proporcionando a visita no local. Isso foi realizado no blender.

