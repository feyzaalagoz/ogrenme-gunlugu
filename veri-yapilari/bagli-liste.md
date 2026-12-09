# Tek Yönlü Bağlı Liste (Singly Linked List)

## Nerede karşılaştım?
Veri Yapıları dersinde dizilerin sabit boyutlu olmasının yarattığı bellek ve ekleme/silme maliyeti sorunlarına çözüm ararken karşılaştım.

## Ne öğrendim?
Bağlı liste, verilerin bellekte ardışık değil, her biri bir sonraki düğümün adresini (işaretçisini) tutan düğümler (node) halinde saklandığı dinamik bir veri yapısıdır. Başa eleman ekleme işlemi O(1) karmaşıklığında gerçekleşir.

## Örnek
`struct Node { int data; Node* next; };`

## Kaynak
[GeeksforGeeks - Singly Linked List](https://www.geeksforgeeks.org/dsa/singly-linked-list/)
