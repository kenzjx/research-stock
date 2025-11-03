# Research Stock

## Roadmap Nghien Cuu Co Phieu
- Xac dinh muc tieu dau tu (tang truong, co tuc, gia tri), khau vi rui ro va danh sach nganh uu tien.
- Sanger dinh luong: dung screener loc theo von hoa, P/E, P/B, tang truong EPS, bien loi nhuan, no/von chu, thanh khoan; theo doi bien dong gia va khoi luong.
- Phan tich nganh: danh gia chu ky, canh tranh, quy dinh, xu huong vi mo; chon doanh nghiep dau nganh hoac co loi the ben vung.
- Danh gia doanh nghiep: chat luong quan tri, mo hinh kinh doanh, thi phan; tang truong doanh thu/loi nhuan, dong tien tu do, cau truc von, kha nang chi tra co tuc.
- Dinh gia va kich ban: su dung P/E, P/B so sanh, DCF, EV/EBITDA; xay dung kich ban co so/tich cuc/tieu cuc, xac dinh gia hop ly va bien an toan.
- Yeu to bo sung: theo doi tin tuc, thay doi lanh dao, giao dich noi bo, danh gia ESG; xem xet thanh khoan va han muc so huu nuoc ngoai.
- Luan diem dau tu: viet ngan gon (ly do mua, catalyst, risk triggers), muc tieu gia, thoi gian nam giu, muc chiu lo.
- Quan tri rui ro: da dang hoa, xac dinh ty trong, dat stop-loss/trailing stop, theo doi chi bao rui ro (tang no, giam bien loi nhuan, sut dong tien).
- Theo doi va danh gia: lap bang KPI, su kien; cap nhat dinh gia dinh ky; len ke hoach hanh dong khi thay doi luan diem.
- Ghi chep va cai tien: luu ho so nghien cuu, nhat ky giao dich; rut kinh nghiem sau moi khoan dau tu.

## Chi So Co Ban
- `EPS = (Loi nhuan sau thue - Co tuc uu dai) / So co phieu luu hanh binh quan`.
- `P/E = Gia co phieu hien tai / EPS`.
- `P/B = Gia co phieu / (Von chu so huu / So co phieu luu hanh)`.
- `EV = Von hoa + No vay - Tien mat` va `EV/EBITDA = EV / EBITDA`.
- Bien loi nhuan: `Gross = Loi nhuan gop / Doanh thu`, `Operating = Loi nhuan HDKD / Doanh thu`, `Net = LNST / Doanh thu`.
- `ROE = LNST / Von chu binh quan`, `ROA = EBIT * (1 - thue suat) / Tong tai san binh quan`.
- `CAGR = (Gia tri cuoi / Gia tri dau)^(1/nam) - 1`.
- `FCFF = EBIT*(1 - thue suat) + Khau hao - CAPEX - Delta von luu dong`; `FCF yield = FCFF / Von hoa`.
- Do don bay: `D/E = Tong no / Von chu`, `Net debt/EBITDA = (No vay - Tien mat)/EBITDA`, `Current ratio = Tai san NH / No NH`.
- Co tuc: `Dividend yield = Co tuc tien mat / Gia co phieu`, `Payout ratio = Co tuc / EPS`.
- Chi bao thi truong: `Beta`, `Volatility`, RSI/MACD khi can.

## Luot Do Kich Ban
- Xac dinh bien chinh (doanh thu, bien loi nhuan, CAPEX, WACC) va thu thap gia dinh tu lich su, huong dan doanh nghiep.
- Xay dung kich ban co so, tich cuc, tieu cuc voi du bao doanh thu, chi phi, EBIT, dong tien.
- Dinh gia moi kich ban bang P/E, EV/EBITDA, DCF; tinh upside/downside va bien an toan.
- Lap luot do quy trinh: thu thap du lieu -> chon bien nhay cam -> xay dung bo gia dinh -> du phong BCTC -> dinh gia -> so sanh gia thi truong -> danh gia rui ro -> ra luan diem dau tu.
- Tao bang nhay cam, bieu do tornado/quat, hoac mo phong Monte Carlo (pandas/numpy) va truc quan Power BI/Tableau.
- Lap checklist theo doi, cap nhat mo hinh khi lech gia dinh, dieu chinh luan diem va hanh dong.