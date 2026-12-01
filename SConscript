import os

from building import DefineGroup, GetCurrentDir, GetDepend

cwd = GetCurrentDir()
modules = ['hal', 'hal_cortex', 'hal_flash', 'hal_flash_ex', 'hal_gpio',
           'hal_pwr', 'hal_pwr_ex', 'hal_rcc', 'hal_rcc_ex']

if GetDepend('RT_USING_SERIAL'):
    modules += ['hal_uart', 'hal_uart_ex']

if GetDepend('RT_SERIAL_USING_DMA'):
    modules += ['hal_dma', 'hal_dma_ex']

src = [os.path.join('Src', 'stm32u3xx_' + module + '.c') for module in modules]
group = DefineGroup('STM32U3 HAL', src, depend=['PKG_USING_STM32U3_HAL_DRIVER'],
                    CPPPATH=[os.path.join(cwd, 'Inc')], CPPDEFINES=['USE_HAL_DRIVER'])

Return('group')
