#include<iostream>
#include<cmath>
using namespace std;
int main ()
{
int size=5;
double ma[20];
double mark;
double max=0;
double total_mark=0;
double avr;
int i;
bool ra;
int index;
bool de;
double foundMark;
for(i=0;i<size;i++){
 cout<<"Enter Mark"<<endl;
  cin>>ma[i];
  total_mark+=ma[i];
  if(fmod(ma[i],2) ==0)
  cout<<"The Mark Is Even"<<endl;  
  else{
  cout<<"The Mark Is Odd"<<endl;   
  }
}  
for(i=0;i<size;i++){
if(ma[i]>max)
  max=ma[i];
}
 cout<<"max= "<<max<<endl;
avr=total_mark/size;
cout<<"avr="<<avr<<endl;
  cout<<"Do you Need Add Extra Mark ? if yes input 1 if no input 0"<<endl;
  cin>>ra;
  if(ra==1){
  cout<<"MA Before edit"<<endl;
  for(i=0;i<size;i++){
  cout<<"ma["<<i<<"]="<<ma[i]<<endl; }
  cout<<"Enter Mark"<<endl;
  cin>>mark;
  cout<<"Enter Index"<<endl;
  cin>>index;
  if(index>size||0>index)
  cout<<"Invalid Index"<<endl;
  else{
  for(i=size;index<i;i--){
    ma[i]=ma[i-1];}
  ma[index]=mark;
  size++;
  cout<<"MA After edit"<<endl;
  for(i=0;i<size;i++)
  cout<<"ma["<<i<<"]="<<ma[i]<<endl;
  }}
  if(ra==0){
  cout<<"You Need Delete Any Mark? if yes input1 no input 0"<<endl;
  cin>>de;
  if(de==1){
  cout<<"MA Before Edit"<<endl;
  for(i=0;i<size;i++){
  cout<<"ma["<<i<<"]="<<ma[i]<<endl;}
  cout<<"Enter Index You Delete"<<endl;
   cin>>index;
  if(index>=size||0>index)
  cout<<"Invalid Index"<<endl;
  else{
  for(i=index;i<size-1;i++){
    ma[i]=ma[i+1];}
  size--;
    cout<<"MA After edit"<<endl;
  for(i=0;i<size;i++){
  cout<<"ma["<<i<<"]="<<ma[i]<<endl;}}}
   if(de==0)
    for(i=0;i<size;i++){
  cout<<"ma["<<i<<"]="<<ma[i]<<endl;}   
  }
cout<<"Enter Found Mark"<<endl;
cin>>foundMark; 
for(i=0;i<size;i++){
  if(foundMark==ma[i]){
  index=i;
  cout<<"Index="<<i<<endl;
  cout<<"Found Mark"<<endl;
  break;}}   
  if(i==size)
  cout<<"Not Found"<<endl;
  return 0;
}
