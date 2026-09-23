# njs-modbus v5.0.1

## Enumerations

*   [ErrorCode](Enumeration.ErrorCode)
*   [FunctionCode](Enumeration.FunctionCode)
*   [PhysicalLayerState](Enumeration.PhysicalLayerState)
*   [PipelineLayerState](Enumeration.PipelineLayerState)

## Classes

*   [AbstractPhysicalLayer](Class.AbstractPhysicalLayer)
*   [AbstractPipelineLayer](Class.AbstractPipelineLayer)
*   [AbstractProtocolLayer](Class.AbstractProtocolLayer)
*   [AsciiProtocolLayer](Class.AsciiProtocolLayer)
*   [ModbusError](Class.ModbusError)
*   [ModbusMaster](Class.ModbusMaster)
*   [ModbusSlave](Class.ModbusSlave)
*   [RtuProtocolLayer](Class.RtuProtocolLayer)
*   [SerialPhysicalLayer](Class.SerialPhysicalLayer)
*   [SerialPipelineLayer](Class.SerialPipelineLayer)
*   [TcpClientPhysicalLayer](Class.TcpClientPhysicalLayer)
*   [TcpPipelineLayer](Class.TcpPipelineLayer)
*   [TcpProtocolLayer](Class.TcpProtocolLayer)
*   [TcpServerPhysicalLayer](Class.TcpServerPhysicalLayer)
*   [TlsClientPhysicalLayer](Class.TlsClientPhysicalLayer)
*   [TlsPipelineLayer](Class.TlsPipelineLayer)
*   [TlsServerPhysicalLayer](Class.TlsServerPhysicalLayer)
*   [UdpClientPhysicalLayer](Class.UdpClientPhysicalLayer)
*   [UdpClientPipelineLayer](Class.UdpClientPipelineLayer)
*   [UdpServerPhysicalLayer](Class.UdpServerPhysicalLayer)
*   [UdpServerPipelineLayer](Class.UdpServerPipelineLayer)
*   [UnauthorizedAccessError](Class.UnauthorizedAccessError)

## Interfaces

*   [AbstractPipelineAdapter](Interface.AbstractPipelineAdapter)
*   [AbstractPipelineAdapterEvents](Interface.AbstractPipelineAdapterEvents)
*   [AccessAuditEvent](Interface.AccessAuditEvent)
*   [AccessAuthorizer](Interface.AccessAuthorizer)
*   [ApplicationDataUnit](Interface.ApplicationDataUnit)
*   [AsciiProtocolLayerOptions](Interface.AsciiProtocolLayerOptions)
*   [ConnectionSecurityOptions](Interface.ConnectionSecurityOptions)
*   [CustomFunctionCode](Interface.CustomFunctionCode)
*   [DeviceIdentification](Interface.DeviceIdentification)
*   [FrameErrorEvent](Interface.FrameErrorEvent)
*   [ModbusMasterOptions](Interface.ModbusMasterOptions)
*   [ModbusResponse](Interface.ModbusResponse)
*   [ModbusSlaveOptions](Interface.ModbusSlaveOptions)
*   [ModbusUnitModel](Interface.ModbusUnitModel)
*   [PipelineFaultEvent](Interface.PipelineFaultEvent)
*   [ProtocolExceptionEvent](Interface.ProtocolExceptionEvent)
*   [RtuProtocolLayerOptions](Interface.RtuProtocolLayerOptions)
*   [SerialPhysicalLayerOptions](Interface.SerialPhysicalLayerOptions)
*   [ServerId](Interface.ServerId)

## Type Aliases

*   [AccessAuditEventType](TypeAlias.AccessAuditEventType)
*   [FrameErrorEventType](TypeAlias.FrameErrorEventType)
*   [ModbusFrame](TypeAlias.ModbusFrame)
*   [ModbusQueueStrategy](TypeAlias.ModbusQueueStrategy)
*   [PipelineFaultEventType](TypeAlias.PipelineFaultEventType)
*   [ProtocolExceptionEventType](TypeAlias.ProtocolExceptionEventType)
*   [TcpConnectionSecurityOptions](TypeAlias.TcpConnectionSecurityOptions)
*   [TlsConnectionSecurityOptions](TypeAlias.TlsConnectionSecurityOptions)
*   [UdpConnectionSecurityOptions](TypeAlias.UdpConnectionSecurityOptions)
*   [WhitelistEntry](TypeAlias.WhitelistEntry)

## Variables

*   [NJS\_MODBUS\_VERSION](Variable.NJS_MODBUS_VERSION)

## Functions

*   [crc](Function.crc)
*   [generateAduHashFingerprint](Function.generateAduHashFingerprint)
*   [getCodeByError](Function.getCodeByError)
*   [getErrorByCode](Function.getErrorByCode)
*   [getErrorCodeByMessage](Function.getErrorCodeByMessage)
*   [lrc](Function.lrc)
