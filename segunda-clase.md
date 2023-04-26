#include "CLASE01.H"
#include "CLASE01.cpp"

#ifndef CLASE02_H
#define CLASE02_H


#include <iostream>

using namespace std; 


class CLASE02 {
    protected:
        CLASE01 objeto;
    private:

    int entero;
    float flotante;

    public:
        CLASE01 objeto;
        CLASE02();
        CLASE02(int, float, CLASE01&);
        void setentero(int);
        void setflotante(float);
        int getentero(int);
        float getflotante(float);
        friend ostream& operador <<(ostream&, CLASE02&);
}

CLASE02::CLASE02(){
    entero = 0;
    flotante = 0;
}

clase01::clase01(int i,float y, CLASE01&%, ): objetoprotected (x), objetoprivate (x), objetopublic(x){
    entero = i;
    flotante = y;
}