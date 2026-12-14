# phan tich loi: gop danh sach phat duoc chia se

## 1. hinh ve hai danh sach sau lenh target.tail.next = source.head

sau lenh target.tail.next = source.head (voi target = mine, source = shared):

```
mine (target):
  head -> [ZM001] -> [ZM002] -> [ZM003] -> [ZM003] -> [ZM004] -> [ZM005] -> None
                 ^              ^
               tail            (cac node nay thuoc ve shared)

shared (source):
  head -> [ZM003] -> [ZM004] -> [ZM005] -> None
          ^
        tail
```

- node ZM003 thu hai, ZM004, ZM005 van thuoc ve danh sach shared (source).
- chung chi duoc tro den tu danh sach mine thong qua lien ket mine.tail.next.
- hai danh sach dang chia se chung cac node tu ZM003 (cua shared) tro di.

## 2. vi sao ZM006 xuat hien trong danh sach cua toi?

vi hai danh sach dung chung cac node sau diem noi.

khi goi shared.add_last("ZM006"):

- phuong thuc add_last gan node moi vao shared.tail.next va cap nhat shared.tail.
- do mine dang tro vao cung chuoi node do (tu ZM003 cua shared tro di), nen khi shared noi them ZM006 vao cuoi chuoi, danh sach cua toi cung thay duoc node ZM006 khi duyet tu head cua mine.

day chinh la hau qua cua viec hai danh sach khong doc lap (aliasing / shared structure).

## 3. mine.tail tro toi dau sau lenh noi? goi mine.add_last("ZM007") thi hai danh sach ra sao?

sau lenh noi:

- mine.tail van tro toi node ZM003 cu (node cuoi cua mine truoc khi noi).
- ma cu khong cap nhat target.tail.

neu goi mine.add_last("ZM007"):

- add_last se thuc hien: mine.tail.next = node(ZM007) roi mine.tail = node(ZM007).
- luc nay lien ket tu ZM003 (cua mine) bi ghi de, cat dut chuoi ZM003 -> ZM004 -> ZM005 cua shared.
- ket qua:
  - danh sach cua toi: ZM001 -> ZM002 -> ZM003 -> ZM007 -> None
  - danh sach cua ban: ZM003 -> ZM004 -> ZM005 -> None (van con, vi head cua shared van tro dung chuoi cu; chi bi mat lien ket tu phia mine).

## 4. cach dua tung bai cua source vao target de hai danh sach doc lap

phai tao node moi cho moi bai duoc them vao target, khong duoc tai su dung node cua source.

cach dung: duyet tung node cua source, voi moi bai chua co trong target thi goi target.add_last(value).

phuong thuc add_last cua Playlist da lam dung viec nay:

- tao Node moi.
- tu cap nhat head (neu danh sach rong), tail va size.

## 5. cach kiem tra bai da co; khi nao tang bien dem

dung phuong thuc find(value) co san:

- find tra ve vi tri (int) neu tim thay, hoac None neu khong co.

logic:

```
if target.find(current.value) is None:
    target.add_last(current.value)
    added += 1
```

chi tang bien dem khi thuc su them bai moi (tuc la khi find tra ve None).

## 6. vi sao target rong bao AttributeError? cach moi co can xu ly rieng khong?

khi target rong:

- target.tail la None.
- lenh target.tail.next = source.head tuong duong None.next = ... -> AttributeError: 'NoneType' object has no attribute 'next'.

cach lam moi khong can xu ly rieng truong hop target rong, vi:

- add_last da xu ly dung khi self.head is None (tu gan ca head va tail).
- find tren danh sach rong tra ve None ngay.

## 7. chi phi cua cach lam dung theo n va m; phan ton nhat

- n = so bai cua target
- m = so bai cua source

voi moi bai trong source (m lan):

- goi find -> duyet toi da n node -> O(n)
- neu chua co thi goi add_last -> O(1)

tong chi phi: O(n x m)

phan ton nhat la cac lan goi find (moi lan quet gan nhu toan bo target).

## 8. khi nao noi thang hai danh sach la chap nhan duoc?

noi thang (target.tail.next = source.head va cap nhat tail, size) chi chap nhan duoc khi:

1. khong can kiem tra trung (cho phep bai trung hoac chac chan khong trung).
2. hai danh sach khong can doc lap sau khi noi - tuc la sau thao tac nay, source se khong con duoc su dung doc lap nua (source duoc chuyen giao hoan toan cho target, hoac source se bi huy).
3. can hieu nang O(1) va chap nhan duoc viec chia se cau truc du lieu.

vi du dien hinh: thao tac noi hai danh sach roi bo danh sach nguon trong cac thuat toan chia de tri hoac merge cua merge-sort tren linked list.
