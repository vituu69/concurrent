primero codigo 

package main

import (
	"fmt"
	"math/rand"
	"sync"
	"time"
)

type Order struct {
	ID     int
	Status string
	mu     sync.Mutex
}

var (
	totalUpdates int
	updateMutex  sync.Mutex
)

func main() {
	var wg sync.WaitGroup

	wg.Add(3)

	

	orders := genereteOrders(20)

	go func() {
		defer wg.Done()
		processsOrder(orders)
	}()

	go func() {
		defer wg.Done()
		go reportOrderStatus(orders)
	}()

	for i := 0; i < 3; i++ {
		go func() {
			defer wg.Done()
			for _, order := range orders {
				updateOrderStatuses(order)
			}
		}()
	}

	wg.Wait()

	reportOrderStatus(orders)
	fmt.Println("todas operações completas. saindo")
	fmt.Println()
}

func updateOrderStatuses(order *Order) {
	order.mu.Lock()
	time.Sleep(
		time.Duration(rand.Intn(300)) *
			time.Millisecond,
	)
	status := []string{
		"Processing", "Shipped", "Delivered",
	}[rand.Intn(3)]
	order.Status = status
	fmt.Printf(
		"Updated order %d status %s\n",
		order.ID, status,
	)
	order.mu.Unlock()

	updateMutex.Lock()
	defer updateMutex.Unlock()

	correntUpdate := totalUpdates
	time.Sleep(5 * time.Millisecond)
	totalUpdates = correntUpdate + 1
}

func reportOrderStatus(orders []*Order) {
	for i := 0; i < 5; i++ {
		time.Sleep(1 * time.Second)
		fmt.Println("\n--- Order status repot ---")
		for _, order := range orders {
			fmt.Printf(
				"Order %d: %s\n",
				order.ID, order.Status,
			)
		}
		fmt.Println("-----------------------------")
	}
}

func processsOrder(orders []*Order) {
	for _, order := range orders {

		time.Sleep(time.Duration(rand.Intn(500)) *
			time.Millisecond,
		)
		fmt.Printf("Processando Order %d\n", order.ID)
	}
}

func genereteOrders(count int) []*Order {
	Orders := make([]*Order, count)
	for i := 0; i < count; i++ {
		Orders[i] = &Order{
			ID: i + 1, Status: "Pending",
		}
	}
	return Orders
}
