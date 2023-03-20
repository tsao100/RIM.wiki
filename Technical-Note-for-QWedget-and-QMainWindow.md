```

RIM::RIM(QWidget *parent)
    : QMainWindow(parent)
{
    ui.setupUi(this);


    QObject::connect(ui.openAction, &QAction::triggered, [&]() {
        QString fileName = QFileDialog::getOpenFileName(this, QObject::tr("Open File"), "D:\\AlignmentTools\\ini",
                 QObject::tr("All Files (*.prj)"));
        if (!fileName.isEmpty()) {
            // Do something with the selected file here
            qDebug() << "Selected file:" << fileName;
            ReadPrj(fileName);
        }
        });

    QObject::connect(ui.helloAction, &QAction::triggered, [&]() {
        QMessageBox::question(this, "Message", "Hello!", QMessageBox::Yes | QMessageBox::No);
        });


}

```
```
Parent window of QFileDialog is RIM(Derive from QMainWindow), therefore getOpenFileName(this,...), getOpenFileName(nullptr,...)  are correct. 
(QWidget *parent) is parent of QMainWindow, if use getOpenFileName(parent,...), the RIM app will crash in release build.
```
