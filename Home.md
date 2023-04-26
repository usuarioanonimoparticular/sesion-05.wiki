Welcome to the sesion-05 wiki!
#ifndef CLASE01_H
#define CLASE01_H


#include <iostream>

using namespace std; 


class CLASE01 {
    private:

    int entero;
    float flotante;

    public:

        CLASE01();
        CLASE01(int, float);
        void setentero(int);
        void setflotante(float);
        int getentero(int);
        float getflotante(float);
        friend ostream& operador <<(ostream&, CLASE01&);
}

CLASE01::CLASE01(){
    entero = 0;
    flotante = 0;
}

CLASE01::CLASE01(int i,float y){
    entero = i;
    flotante = y;
}
