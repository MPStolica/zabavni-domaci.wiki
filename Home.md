type
TOperationType = (otNone, otPlus, otMinus, otMultiply, otDivide);
TForm1 = class(TForm)
    Button1: TButton;
    Button10: TButton;
    Button11: TButton;
    Button12: TButton;
    Button13: TButton;
    Button14: TButton;
    Button15: TButton;
    Button2: TButton;
    Button3: TButton;
    Button4: TButton;
    Button5: TButton;
    Button6: TButton;
    Button7: TButton;
    Button8: TButton;
    Button9: TButton;
    Edit1: TEdit;
    procedure Button1Click(Sender: TObject);
    procedure Button2Click(Sender: TObject);
    procedure Button3Click(Sender: TObject);
    procedure Button4Click(Sender: TObject);
    procedure Button5Click(Sender: TObject);
    procedure Button6Click(Sender: TObject);
    procedure Button7Click(Sender: TObject);
    procedure Button8Click(Sender: TObject);
    procedure Button9Click(Sender: TObject);
    procedure Button10Click(Sender: TObject);
    procedure Button11Click(Sender: TObject);
    procedure Button12Click(Sender: TObject);
    procedure Button13Click(Sender: TObject);
    procedure Button14Click(Sender: TObject);
    procedure Button15Click(Sender: TObject);
  private
    { private declarations }
    SelectedOperation: TOperationType;
    PrviBroj:longint;
    DrugiBroj:longint;
    doClearDisplay: boolean;  // za unošenje drugog broja
    procedure AddDigit(const pDigit: byte);
    procedure StoreOperation(const pOperation: TOperationType);
    function PrikazanaVrednost:longint;
  public
    { public declarations }
  end;

var
  Form1: TForm1;
  rezultat:longint;

implementation

{$R *.lfm}

{ TForm1 }

procedure TForm1.Button1Click(Sender: TObject);
begin
  AddDigit(TButton(Sender).Tag) //preko taga buttona određuje se unošena cifra
end;

procedure TForm1.Button2Click(Sender: TObject);
begin
AddDigit(TButton(Sender).Tag)
end;

procedure TForm1.Button3Click(Sender: TObject);
begin
AddDigit(TButton(Sender).Tag)
end;

procedure TForm1.Button4Click(Sender: TObject);
begin
AddDigit(TButton(Sender).Tag)
end;

procedure TForm1.Button5Click(Sender: TObject);
begin
AddDigit(TButton(Sender).Tag)
end;

procedure TForm1.Button6Click(Sender: TObject);
begin
AddDigit(TButton(Sender).Tag)
end;

procedure TForm1.Button7Click(Sender: TObject);
begin
AddDigit(TButton(Sender).Tag)
end;

procedure TForm1.Button8Click(Sender: TObject);
begin
AddDigit(TButton(Sender).Tag)
end;

procedure TForm1.Button9Click(Sender: TObject);
begin
AddDigit(TButton(Sender).Tag)
end;

procedure TForm1.AddDigit(const pDigit: byte);
begin
if doClearDisplay then begin
edit1.text:= '0';
docleardisplay:= false;
end;
if length(edit1.text) < 8 then begin
if edit1.text = '0' then
edit1.text:=IntToStr(pDigit)       //uklanja broj nakon unošenja
else
edit1.text:=edit1.Text+inttostr(pDigit)
  end;
end;
end.

procedure TForm1.StoreOperation(const pOperation: TOperationType);
begin
SelectedOperation:=pOperation;
PrviBroj:=PrikazanaVrednost;
doClearDisplay:=true;
end;

function TForm1.PrikazanaVrednost: longint;
begin
rezultat:=strtoint(edit1.text);
end;

procedure TForm1.Button10Click(Sender: TObject);
begin
  AddDigit(TButton(Sender).Tag);
end;

procedure TForm1.Button11Click(Sender: TObject);
begin
  storeoperation(otplus);
end;

procedure TForm1.Button12Click(Sender: TObject);
begin
  storeoperation(otminus);
end;

procedure TForm1.Button13Click(Sender: TObject);
begin
  storeoperation(otmultiply);
end;

procedure TForm1.Button14Click(Sender: TObject);
begin
  storeoperation(otdivide);
end;

procedure TForm1.Button15Click(Sender: TObject);
begin
case SelectedOperation of
otPlus:edit1.text:=inttostr(PrviBroj+PrikazanaVrednost);
otMinus:edit1.text:=intTostr(PrviBroj-PrikazanaVrednost);
otMultiply:edit1.Text:=inttostr(PrviBroj*PrikazanaVrednost);
otDivide:edit1.text:=inttostr(PrviBroj div PrikazanaVrednost);
end;
  end;
end;
end.
                            