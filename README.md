# c-calculator-app
//math calc. in making
//#include <iostream>

int main(){
char op;
double int_1;
double int_2;
double result;
char keepgoing = 'y';

std :: cout <<"************CALCULATOR************"<<'\n';
while(keepgoing == 'y' ||keepgoing == 'Y')
{std :: cout <<"Enter an operator (+,-,/,*): "<<'\n';
std :: cin >> op;

std :: cout <<"int_1 : "<<'\n';
std :: cin >> int_1;

std :: cout <<"int_2 : "<<'\n';
std :: cin >> int_2;

switch(op){
  case '+':
  result = int_1 + int_2;
  std :: cout <<"Result : "<<result<<'\n';
  break;

   case '-':
  result = int_1 - int_2;
  std :: cout <<"Result : "<<result<<'\n';
  break;

   case '/':
  result = int_1 / int_2;
  std :: cout <<"Result : "<<result<<'\n';
  break;

   case '*':
  result = int_1 * int_2;
  std :: cout <<"Result : "<<result<<'\n';
  break;

  default:
  std :: cout <<"Invalid operator"<<'\n';
  break;

}

std :: cout <<"DO YOU WANT TO CONTINUE??  : (y/n) "<<'\n';
std :: cin >>keepgoing;
//std :: cout <<" MAYBE LATER :) "<<'\n';

}
//std :: cout <<"Enter an operator (+,-,/,*): "<<'\n';
//std :: cin >> op;

//std :: cout <<"int_1 : "<<'\n';
//std :: cin >> int_1;

//std :: cout <<"int_2 : "<<'\n';
//std :: cin >> int_2;

//switch(op){
//  case '+':
 // result = int_1 + int_2;
  //std :: cout <<"Result : "<<result<<'\n';
  //break;

   //case '-':
  //result = int_1 - int_2;
  //std :: cout <<"Result : "<<result<<'\n';
  //break;

   //case '/':
  //result = int_1 / int_2;
  //std :: cout <<"Result : "<<result<<'\n';
  //break;

   //case '*':
  //result = int_1 * int_2;
  //std :: cout <<"Result : "<<result<<'\n';
  //break;

  //default:
  //std :: cout <<"Invalid operator"<<'\n';
//}

//std :: cout <<"DO YOU WANT TO CONTINUE?? (y/n) : "<<'\n';
//std :: cin >>keepgoing;

//std :: cout <<" MAYBE LATER :) "<<'\n';

std :: cout <<" MAYBE LATER :) "<<'\n';
std :: cout <<"**********************************";
  return 0;
}
