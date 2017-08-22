Here is one way to handle Modbus Master logging:

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Threading.Tasks;
using NModbus;

namespace Cas.Dcv.AutomatedTests
{
    public abstract class ModbusMasterLoggerBase : IModbusMaster
    {
        private readonly IModbusMaster _master;

        protected ModbusMasterLoggerBase(IModbusMaster master)
        {
            if (master == null) throw new ArgumentNullException(nameof(master));
            
            _master = master;
            
        }

        protected virtual string FormatException(Exception ex)
        {
            return ex.Message;
        }

        protected virtual void LogAction(
            Action<IModbusMaster> action, 
            byte slaveAddress, 
            ushort startAddress, 
            ushort numberOfPoints, 
            string formattedValue, 
            [CallerMemberName]string methodName = null)
        {
            try
            {
                Log($" {methodName}({slaveAddress}, {startAddress}, {numberOfPoints})");

                Log(formattedValue);

                action(_master);

                Log($"  Completed.");
            }
            catch (Exception e)
            {
                Log($"  Failed: {e.Message}");
                throw;
            }
        }
        protected virtual async Task LogActionAsync(
            Func<IModbusMaster, Task> action,
            byte slaveAddress,
            ushort startAddress,
            ushort numberOfPoints,
            string formattedValue,
            [CallerMemberName]string methodName = null)
        {
            try
            {
                Log($" {methodName}({slaveAddress}, {startAddress}, {numberOfPoints})");

                Log(formattedValue);

                await action(_master);

                Log($"  Completed.");
            }
            catch (Exception e)
            {
                Log($"  Failed: {FormatException(e)}");
                throw;
            }
        }


        protected virtual TResult LogFunc<TResult>(Func<IModbusMaster, TResult> func, byte slaveAddress, ushort startAddress,
            ushort numberOfPoints, Func<TResult, string>  outputFormatter, [CallerMemberName] string methodName = null)
        {
            try
            {
                Log($" {methodName}({slaveAddress}, {startAddress}, {numberOfPoints})");

                TResult result =  func(_master);

                Log($"  Completed: {outputFormatter(result)}");

                return result;
            }
            catch (Exception e)
            {
                Log($"  Failed: {FormatException(e)}");
                throw;
            }
        }

        protected virtual async Task<TResult> LogFuncAsync<TResult>(
            Func<IModbusMaster, Task<TResult>> func,
            byte slaveAddress, 
            ushort startAddress,
            ushort numberOfPoints, 
            Func<TResult, string> outputFormatter, 
            [CallerMemberName] string methodName = null)
        {
            try
            {
                Log($" {methodName}({slaveAddress}, {startAddress}, {numberOfPoints})");

                TResult result = await func(_master);

                Log($"  Completed: {outputFormatter(result)}");

                return result;
            }
            catch (Exception e)
            {
                Log($"  Failed: {e.Message}");
                throw;
            }
        }

        protected abstract void Log(string message);

        protected virtual string FormatPoint(bool value)
        {
            return $"  {value}";
        }

        protected virtual string FormatPoint(ushort value)
        {
            return $"  {value}";
        }

        protected string FormatPoints(bool[] values)
        {
            IEnumerable<string> stringValues = values.Select(FormatPoint);

            return string.Join(Environment.NewLine, stringValues);
        }

        protected string FormatPoints(ushort[] values)
        {
            IEnumerable<string> stringValues = values.Select(FormatPoint);

            return string.Join(Environment.NewLine, stringValues);
        }

        public bool[] ReadCoils(byte slaveAddress, ushort startAddress, ushort numberOfPoints)
        {
            return LogFunc(
                m => m.ReadCoils(slaveAddress, startAddress, numberOfPoints), 
                slaveAddress, 
                startAddress, 
                numberOfPoints, 
                FormatPoints);
        }

        public Task<bool[]> ReadCoilsAsync(byte slaveAddress, ushort startAddress, ushort numberOfPoints)
        {
            return LogFuncAsync(m => m.ReadCoilsAsync(slaveAddress, startAddress, numberOfPoints),
                slaveAddress,
                startAddress,
                numberOfPoints,
                FormatPoints);
        }

        public bool[] ReadInputs(byte slaveAddress, ushort startAddress, ushort numberOfPoints)
        {
            return LogFunc(
                m => m.ReadInputs(slaveAddress, startAddress, numberOfPoints),
                slaveAddress,
                startAddress,
                numberOfPoints,
                FormatPoints);
        }

        public Task<bool[]> ReadInputsAsync(byte slaveAddress, ushort startAddress, ushort numberOfPoints)
        {
            return LogFuncAsync(
                m => m.ReadInputsAsync(slaveAddress, startAddress, numberOfPoints),
                slaveAddress,
                startAddress,
                numberOfPoints,
                FormatPoints);
        }

        public ushort[] ReadHoldingRegisters(byte slaveAddress, ushort startAddress, ushort numberOfPoints)
        {
            return LogFunc(
                m => m.ReadHoldingRegisters(slaveAddress, startAddress, numberOfPoints),
                slaveAddress,
                startAddress,
                numberOfPoints,
                FormatPoints);
        }

        public Task<ushort[]> ReadHoldingRegistersAsync(byte slaveAddress, ushort startAddress, ushort numberOfPoints)
        {
            return LogFuncAsync(
                m => m.ReadHoldingRegistersAsync(slaveAddress, startAddress, numberOfPoints),
                slaveAddress,
                startAddress,
                numberOfPoints,
                FormatPoints);
        }

        public ushort[] ReadInputRegisters(byte slaveAddress, ushort startAddress, ushort numberOfPoints)
        {
            return LogFunc(
                m => m.ReadInputRegisters(slaveAddress, startAddress, numberOfPoints),
                slaveAddress,
                startAddress,
                numberOfPoints,
                FormatPoints);
        }

        public Task<ushort[]> ReadInputRegistersAsync(byte slaveAddress, ushort startAddress, ushort numberOfPoints)
        {
            return LogFuncAsync(
                m => m.ReadInputRegistersAsync(slaveAddress, startAddress, numberOfPoints),
                slaveAddress,
                startAddress,
                numberOfPoints,
                FormatPoints);
        }

        public void WriteSingleCoil(byte slaveAddress, ushort coilAddress, bool value)
        {
            LogAction(m => m.WriteSingleCoil(slaveAddress, coilAddress, value),
                slaveAddress, 
                coilAddress, 
                1, 
                FormatPoint(value));
        }

        public Task WriteSingleCoilAsync(byte slaveAddress, ushort coilAddress, bool value)
        {
            return LogActionAsync(m => m.WriteSingleCoilAsync(slaveAddress, coilAddress, value),
                slaveAddress,
                coilAddress,
                1,
                FormatPoint(value));
        }

        public void WriteSingleRegister(byte slaveAddress, ushort registerAddress, ushort value)
        {
            LogAction(m => m.WriteSingleRegister(slaveAddress, registerAddress, value),
                slaveAddress,
                registerAddress,
                1,
                FormatPoint(value));
        }

        public Task WriteSingleRegisterAsync(byte slaveAddress, ushort registerAddress, ushort value)
        {
            return LogActionAsync(m => m.WriteSingleRegisterAsync(slaveAddress, registerAddress, value),
                slaveAddress,
                registerAddress,
                1,
                FormatPoint(value));
        }

        public void WriteMultipleRegisters(byte slaveAddress, ushort startAddress, ushort[] data)
        {
            LogAction(m => m.WriteMultipleRegisters(slaveAddress, startAddress, data),
                slaveAddress,
                startAddress,
                (ushort)data.Length,
                FormatPoints(data));
        }

        public Task WriteMultipleRegistersAsync(byte slaveAddress, ushort startAddress, ushort[] data)
        {
            return LogActionAsync(m => m.WriteMultipleRegistersAsync(slaveAddress, startAddress, data),
                slaveAddress,
                startAddress,
                (ushort)data.Length,
                FormatPoints(data));
        }

        public void WriteMultipleCoils(byte slaveAddress, ushort startAddress, bool[] data)
        {
            LogAction(m => m.WriteMultipleCoils(slaveAddress, startAddress, data),
                slaveAddress,
                startAddress,
                (ushort) data.Length,
                FormatPoints(data));
        }

        public Task WriteMultipleCoilsAsync(byte slaveAddress, ushort startAddress, bool[] data)
        {
            return LogActionAsync(m => m.WriteMultipleCoilsAsync(slaveAddress, startAddress, data),
                slaveAddress,
                startAddress,
                (ushort)data.Length,
                FormatPoints(data));
        }

        public ushort[] ReadWriteMultipleRegisters(byte slaveAddress, ushort startReadAddress, ushort numberOfPointsToRead,
            ushort startWriteAddress, ushort[] writeData)
        {
            return LogFunc(m => m.ReadWriteMultipleRegisters(slaveAddress, startReadAddress, numberOfPointsToRead, startWriteAddress, writeData),
                slaveAddress,
                startReadAddress,
                numberOfPointsToRead,
                FormatPoints);
        }

        public Task<ushort[]> ReadWriteMultipleRegistersAsync(byte slaveAddress, ushort startReadAddress, ushort numberOfPointsToRead,
            ushort startWriteAddress, ushort[] writeData)
        {
            return LogFuncAsync(m => m.ReadWriteMultipleRegistersAsync(slaveAddress, startReadAddress, numberOfPointsToRead, startWriteAddress, writeData),
                slaveAddress,
                startReadAddress,
                numberOfPointsToRead,
                FormatPoints);
        }

        public virtual TResponse ExecuteCustomMessage<TResponse>(IModbusMessage request) where TResponse : IModbusMessage, new()
        {
            Log($"Execution a custom message of type '{request.GetType().Name}' expecting a response of type '{typeof(TResponse).Name}'.");

            try
            {
                TResponse response =  _master.ExecuteCustomMessage<TResponse>(request);

                Log("  Completed custom message.");

                return response;
            }
            catch (Exception e)
            {
                Log($"  {FormatException(e)}");
                throw;
            }
        }

        public IModbusTransport Transport => _master.Transport;

        public void Dispose()
        {
            Log("Disposing Modbus Master...");

            _master.Dispose();

            Log("Disposed.");
        }
    }
}
```