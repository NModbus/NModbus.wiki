How to create a slave RTU Network:

```c#
public static async Task StartModbusSerialRtuSlaveNetwork()
{
   using (SerialPort slavePort = new SerialPort("COM5"))
   {
       // configure serial port
       slavePort.BaudRate = 19200;
       slavePort.DataBits = 8;
       slavePort.Parity = Parity.Even;
       slavePort.StopBits = StopBits.One;
       slavePort.Open();

       //Create an instance of the ModbusFactory
       IModbusFactory factory = new ModbusFactory();

       //Create an adapter for the serial port
       var adapter = new SerialPortAdapter(slavePort);

       //Create the slave network
       IModbusSlaveNetwork modbusSlaveNetwork = factory.CreateRtuSlaveNetwork(adapter);

       //Create the slaves
       IModbusSlave slave1 = factory.CreateSlave(1);
       IModbusSlave slave2 = factory.CreateSlave(2);

       //Add the slaves to the network
       modbusSlaveNetwork.AddSlave(slave1);
       modbusSlaveNetwork.AddSlave(slave2);

       await modbusSlaveNetwork.ListenAsync();

       await Task.Delay(1);
    }
}
```
