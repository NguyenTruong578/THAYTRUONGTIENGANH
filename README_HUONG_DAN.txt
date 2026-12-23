TT ENGLISH – MR.TRUONG | GOI CHUAN BI DEPLOY CLOUDFLARE PAGES

Ten du an de xuat: thaytruongtienganh
Dia chi du kien: https://thaytruongtienganh.pages.dev
Luu y: Dia chi chi duoc tao neu ten du an con trong va deploy thanh cong. Goi nay chua duoc dang len Internet.

CAC BUOC DANG WEB LAN DAU (CACH DRAG-AND-DROP)
1. Mo Cốc Cốc, vao https://dash.cloudflare.com/sign-up va tao tai khoan.
2. Xac minh email, dang nhap Cloudflare.
3. Mo Workers & Pages.
4. Chon Create application / Get started, sau do chon Pages (neu duoc hoi).
5. Chon Drag and drop your files.
6. Dat Project name: thaytruongtienganh. Neu Cloudflare bao ten da duoc dung, thu thaytruongtienganh-khao hoac thaytruongtienganh-english.
7. Tai len file ZIP nay (hoac giai nen va keo ca thu muc co index.html va _headers vao vung upload).
8. Chon Deploy site.
9. Cho deploy xong, mo URL Cloudflare hien ra. Kiem tra trang dang nhap, khong dung duong dan file://.
10. Trong Cốc Cốc bam hinh ngoi sao de luu trang; co the bam chuot phai vao tab va chon Ghim tab.

QUAN TRONG – LUA CHON DEPLOY
- Goi nay dung duoc voi Cloudflare Pages Direct Upload.
- Cloudflare ghi ro: mot du an Direct Upload khong the chuyen truc tiep sang Git integration sau nay. Neu muon tu dong deploy moi khi cap nhat ma nguon, can tao du an Git-integrated rieng tu dau.
- Vi vay: neu uu tien co link hoat dong som, dung goi ZIP nay. Neu uu tien tu dong cap nhat ve sau, dung deploy Git-integrated ngay tu dau va upload ma nguon vao GitHub truoc.

GIOI HAN PHIEN BAN HIEN TAI
- Day la ban V12 dong goi de dua len web, khong phai ban da chuyen sang co so du lieu may chu.
- Du lieu localStorage hien tai van nam tren tung trinh duyet/thiet bi; giao bai va ket qua chua tu dong dong bo giua may giao vien va hoc sinh.
- Khong nhap danh sach hoc sinh that len website cong khai truoc khi hoan thanh dang nhap, phan quyen va co so du lieu bao mat.
- File nghe trong V12 van phu thuoc co che phat am thanh trinh duyet; goi nay khong them MP3 thu am rieng.

DU PHONG
Giu nguyen file ZIP goc va sao luu JSON du lieu tu ung dung truoc moi lan nang cap.
