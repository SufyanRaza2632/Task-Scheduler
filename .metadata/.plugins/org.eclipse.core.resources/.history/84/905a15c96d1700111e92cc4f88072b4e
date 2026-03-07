/*
 * main.h
 *
 *  Created on: Mar 2, 2026
 *      Author: sufya
 */

#ifndef MAIN_H_
#define MAIN_H_

/* Stack Memory Calculation Macros*/
#define MAX_TASKS            4
#define TASK_STACK_SIZE      1024U
#define SRAM_START           0x20000000
#define SRAM_SIZE            ((128) * (1024) )
#define SRAM_END             ((SRAM_START) + (SRAM_SIZE))

#define T1_STACK_START       SRAM_END
#define T2_STACK_START	     ((SRAM_END) - (1 * (TASK_STACK_SIZE)))
#define T3_STACK_START	     ((SRAM_END) - (2 * (TASK_STACK_SIZE)))
#define T4_STACK_START	     ((SRAM_END) - (3 * (TASK_STACK_SIZE)))
#define SCHED_STACK_START    ((SRAM_END) - (4 * (TASK_STACK_SIZE)))


//Global variables
uint32_t psp_of_task[MAX_TASKS] = {T1_STACK_START,T2_STACK_START,T3_STACK_START,T4_STACK_START};
uint32_t task_handlers[MAX_TASKS];
uint8_t current_task;

// Peripherals defines

#define SYSTICK_CLK_Hz       16000000U
#define SYST_CSR             0xE000E010 // Systick control status register
#define SYST_RVR             0xE000E014 // Systick Reload value register
#define XPSR_DUMMY_VAL       0x01000000
#define USAGEFAULT_ENABLE    19
#define MEMMANAGEMENTFAULT_ENABLE  17
#define BUSFAULT_ENABLE      18


//Function prototypes
__attribute__ ((naked))void init_scheduler_stack(uint32_t stack_start);
void Configure_Systick_Exception(uint32_t Freq);
void init_task_stack(void);
void enable_processor_faults(void);
void switch_sp_to_psp(void);
uint32_t get_psp_value(void);
void select_new_task(void);



#endif /* MAIN_H_ */
